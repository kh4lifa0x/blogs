---
title: "BTMOB v4.6: Inside a Three-Stage Android Banking RAT"
date: 2026-12-20 11:19:43 +0200
categories: [Malware Analysis]
tags: [android, banking-trojan, rat, btmob, malware-analysis]
description: "Explore BTMOB RAT v4.6, how its session dropper blinds Play Protect and installs the RAT, and key detection indicators."
image:
  path: btmob-v46-cover.jpeg
  alt: "BTMOB v4.6: Inside a Three-Stage Android Banking RAT"
media_subpath: /assets/img/posts/btmob-v4-6-inside-a-three-stage-android-banking-rat
toc: true
---

## Executive summary

BTMOB is an Android remote access trojan (RAT) family distributed as a builder-based malware-as-a-service. Public reporting links it to the SpySolr codebase. RAT stands for remote access trojan, malware that gives an operator interactive control of a victim device. This analysis examines a new build that identifies itself in code as `BT-v4.6`, delivered through a three-stage chain that begins with the APK `14a570f6056609dfa0fbdc53f756c26fd9287622412dd165a28340fb683c2265`.

The chain starts with a packed stub. The stub decrypts a dropper in memory, and the dropper presents a fake Portuguese Google Play update page impersonating Mercado Livre. Before installing the payload, the dropper brings up a VPN that routes only Google Play, Google Play services and Google Services Framework traffic into a tunnel it never reads. It then installs the RAT through a `PackageInstaller` session, which also leaves Android 13+ "restricted settings" protection out of the way.

The final stage, package `com.camel.corp.universalcopy` labeled "Mercado Coletas", abuses Android accessibility for keylogging, lock-screen PIN, pattern and password capture, permission self-granting, anti-removal and remote control. A second, persistent VPN returns NXDOMAIN for Brazilian banking anti-fraud telemetry domains while showing the victim only a blank padlock notification. Static extraction recovered the C2 at `200.9.154.200`, using `/yaarsa/private/yarsap_80541.php` and WebSocket on port 8080.

Every major static finding was validated in an isolated Android 14 sandbox with default-deny egress and a record-only sink. No traffic reached the real C2, and the C2 was not emulated, so remote-command capabilities remain static findings. Artifact names in this post are the sample's obfuscated identifiers, not developer names.

![Stage-2 dropper rendering a fake Google Play update page impersonating Mercado Livre in the analysis sandbox.](01_dropper_fake_play.png){: w="320" }
_Stage-2 dropper rendering a fake Google Play update page impersonating Mercado Livre in the analysis sandbox._

### Key findings

- **Packed loader:** A 4.7 KB stub AES-decrypts a dropper DEX from an asset, loads it with `InMemoryDexClassLoader`, and swaps the application class loader. The manifest is padded to 61.8 MB and one ZIP entry carries a forged encryption flag to break analysis tools.
- **Play Protect blackout:** The dropper's VPN allows only `com.android.vending`, `com.google.android.gms` and `com.google.android.gsf` into a tunnel that is never read, cutting Google's security apps off while the payload installs.
- **Restricted-settings bypass:** The session-based install with a store package source left the accessibility toggle fully available on Android 14. No "Restricted setting" dialog appeared.
- **Device control:** The accessibility service keylogs all apps by default, captured the sandbox PIN into plaintext preferences as `pi:1357:E`, auto-granted permissions, hid its own notifications and blocked removal through Settings.
- **Detection opportunities:** A cleartext HTTP probe to `/yaarsa/private/yarsap_80541.php` about every 22 seconds, distinctive VPN configurations, plaintext DEX markers and a screensaver setting that survives uninstall all give reliable detection points.

## What Is BTMOB v4.6?

- **BTMOB:** An Android RAT family sold as a builder, reported by [Cyble](https://cyble.com/blog/btmob-rat-newly-discovered-android-malware/) in early 2025 as an evolution of SpySolr.
- **BT-v4.6:** The version string hard-coded in the analyzed payload (`ge.a = "BT-v4.6"`), alongside the family token `btmob` and the protocol marker `Slr_client`.
- **Mercado Coletas:** The lure name used by both the dropper and the RAT, presented with the Mercado Livre handshake logo.

The analyzed build is more than a single APK. The outer APK (`com.pulsefcw.coralexq`) is a stub, its decrypted dropper is never written to disk on Android 8.0 and later, and the RAT (`com.camel.corp.universalcopy`) is carried as an encrypted, compressed asset inside the dropper. Each stage adds its own obfuscation.

The lure language, the impersonated brand and the anti-fraud DNS blocklist all point to Brazilian victims. The DNS blocklist covers `caixa.gastecnologia.com.br` and São Paulo-region endpoints. That targeting assessment rests on this sample only and does not describe every BTMOB build.

### Key Terms Used in This Analysis

The technical sections below use Android and reverse-engineering terms that are defined once here.

| Term | Meaning in this analysis |
|---|---|
| APK | The Android app package, a ZIP archive that holds the app's code, resources and manifest. |
| DEX | Dalvik Executable, the compiled code format Android runs. An APK can carry several DEX files, and malware can hide extra DEX code inside encrypted assets. |
| Stub, packer | A small first-stage program whose only job is to decrypt and start the real code, so scanners see almost nothing suspicious in the APK itself. |
| Dropper | A component that delivers and installs a second app, here the RAT. |
| Class loader | The Android component that finds and loads code at runtime. Replacing the app's class loader lets hidden code run as if it had always been part of the app. |
| Accessibility service | An Android feature built for assistive tools. Once enabled, it can read on-screen text and perform taps and gestures in any app, which is why malware abuses it. |
| VPN service (`VpnService`) | An Android API that lets an app route device traffic through itself. It does not need a remote VPN server, so malware can use it to block or redirect traffic locally. |
| `PackageInstaller` session | The modern Android installation API used by app stores. Apps installed this way are treated more like store installs than manual sideloads. |
| Restricted settings | An Android 13+ protection that blocks sensitive permissions, such as accessibility, for apps installed outside session-based installers. |
| Play Protect | Google's built-in app scanner, which checks apps with Google's servers during and after installation. |
| C2 | Command-and-control server, the operator's infrastructure that sends commands to infected devices. |
| NXDOMAIN | The DNS answer meaning "this domain does not exist". Returning it for a real domain makes that service unreachable. |
| AES-CBC, IV | A standard encryption cipher and its initialization vector, the random-looking starting value needed for decryption alongside the key. |
| XOR | A simple reversible operation used to scramble data with a key. It hides strings from casual inspection but offers no real protection once the key is known. |
| PBKDF2 | A function that turns a password into an encryption key by hashing it many times. |
| Control-flow flattening | An obfuscation that breaks a method's logic into scrambled pieces run by a dispatcher loop, making decompiled code hard to follow. |
| JADX, smali | JADX turns DEX back into readable Java; smali is the lower-level assembly-like form used when JADX output is wrong or incomplete. |
| Frida | A dynamic instrumentation tool used here to observe keys and function calls inside the running malware. |
| Foreground service | A long-running background task that Android requires to show a notification. |

## BTMOB Timeline: SpySolr to BT-v4.6

| Date | Milestone |
|---|---|
| 2024 | SpySolr circulates; [Cyble](https://cyble.com/blog/btmob-rat-newly-discovered-android-malware/) later describes BTMOB as its evolution |
| Early 2025 | Cyble analyzes BTMOB v2.5 and documents `/yaarsa/private/yarsap_80541.php` and WebSocket C2 |
| April 2025 | [Zimperium](https://zimperium.com/blog/from-lock-screen-to-wallets-btmob-rat-now-targets-alipay-pins) reports lock-screen and Alipay PIN targeting |
| May 2025 | [BleepingComputer](https://www.bleepingcomputer.com/news/security/inside-the-underground-business-of-btmob-rat/) reports the operators' source-code sale |
| 2025-09-11 | ZIP entry timestamps in the outer stub APK |
| 2026-11-16 | ZIP entry timestamps in the embedded RAT APK |
| 2026-12-16 | `BT-v4.6` chain analyzed statically and validated in an isolated sandbox |

ZIP timestamps are set by the builder and do not prove compile or distribution dates. Version history for v3.x reported by secondary sources was not independently verified.

## Reported ADB Incidents and Device Impact

The investigation brief asked whether ADB-related incidents could be tied to this build. No ADB functionality exists in any of the three stages. There are no ADB strings, no access to `adb_enabled` or developer settings, no port 5555 or `tcpip` logic, and no ADB protocol code. Dynamic analysis showed no ADB-related settings changes or traffic. ADB activity in any related incident therefore has to be explained by a separate mechanism, such as an operator sideloading the dropper over ADB, and should not be attributed to BTMOB from this sample.

The device impact below was observed directly in the sandbox, an Android 14 `google_apis` arm64 emulator with Frida instrumentation.

### Device Impact Observed in the Sandbox

| Environment | Observed behavior |
|---|---|
| Emulator, Build fields not masked | Dropper logs `Installer: env check` and exits; RAT shows "Emulator detected" |
| Emulator, Build fields masked | Full chain: fake Play page, VPN consent, unknown-sources prompt, session install, RAT launch |
| After accessibility is enabled | Notifications and all-files access auto-granted; battery whitelist; screensaver set to `Msss`; launcher alias swapped |
| Lock screen with PIN | PIN captured to `mob_lck`; a wake trampoline occasionally occluded the PIN bouncer |
| Settings | RAT App info page and accessibility toggle dismissed to the home screen within about 1.5 seconds |
| Reboot | RAT idle until first unlock, then restarted with no user action |

The PIN-bouncer interference was intermittent: unlocking succeeded once the trampoline activity had finished.

### Reported Blank Notification

The blank notification comes from the RAT's DNS-filter VPN service `jys5ep.bpqo4h7b3`. It runs as foreground service ID 1001 with `setContentTitle("")`, no content text and the stock padlock icon, so the victim sees an empty "Mercado Coletas" entry in the Silent section. The main RAT service has its own notification (title `&lt;E>`, text of three spaces), but the accessibility service turns that channel off, so it never appears.

![Direct code-only rendering from the recovered source tree. Blank VPN notification and the suppressed main-service notification.](code_s3_notification.png)
_Direct code-only rendering from the recovered source tree. Blank VPN notification and the suppressed main-service notification._

Android requires a visible notification for long-running services. The first block meets that rule with the minimum possible: an empty title, no text, a padlock icon and the lowest importance level, which places it in the Silent section. The second block is the main service's notification, which has placeholder text and is later switched off by the accessibility service, so it never appears at all.

![Notification shade in the sandbox showing the blank 'Mercado Coletas' padlock entry from the RAT's VPN service.](10_notification_shade.png){: w="320" }
_Notification shade in the sandbox showing the blank "Mercado Coletas" padlock entry from the RAT's VPN service._

## Loader Execution Chain

**In plain terms:** the victim installs one app, but three programs run in sequence. The first is a tiny stub that decrypts the second, a dropper that exists only in memory. The dropper shows a fake Play Store update, silences Google's security apps, and installs the third program, the RAT, as a separate app. Each handoff keeps the dangerous code hidden from whatever is inspecting the previous stage.

The chain can be read in four phases: unpacking (steps 1 to 5), social engineering and defense suppression (steps 6 to 8), payload installation (steps 9 to 11) and handoff to the RAT (step 12). The chain runs in this order:

1. The victim launches "Mercado Coletas" (`com.pulsefcw.coralexq`).
2. `Application.attachBaseContext` in `com.mobile.core.service.Cyomivlkw` reads `assets/nfGYKGqqdFuE`.
3. The stub decrypts the asset with AES-256-CBC, using a key built by XORing two 32-byte arrays and the asset's first 16 bytes as the IV.
4. The decrypted DEX is loaded with `InMemoryDexClassLoader` and injected into `LoadedApk.mClassLoader`.
5. The launcher activity `Bfesetyyd`, which exists only in the decrypted DEX, checks `Build.FINGERPRINT` for emulator markers.
6. The dropper renders the fake Google Play page from `main_ui.html`.
7. Tapping "ATUALIZAR" requests VPN consent and starts `Braeoabse`, the Play and GMS blackout VPN.
8. The dropper opens "Install unknown apps" for itself and polls every 300 ms until it is granted.
9. `L0()` decrypts the 5.7 MB asset (AES-256-CBC, then GZIP, then ZIP) and extracts `base.apk`.
10. `T()` installs the RAT through a `PackageInstaller` session, and `Nagkzbddm` forwards the system confirmation.
11. After `INSTALL_SUCCEEDED`, the dropper stops the VPN, deletes the cached APK and records the payload package in preferences.
12. The dropper launches the RAT through a fallback ladder, which ends with `am start --include-stopped-packages` in a shell.

![System install confirmation displayed over the dropper's fake 'Google Play' loading screen.](04_after_unknown_sources.png){: w="320" }
_System install confirmation displayed over the dropper's fake "Google Play" loading screen._

![Direct code-only rendering from the recovered source tree. Stage-2 dropper environment check in Bfesetyyd.onCreate.](code_s2_envcheck.png)
_Direct code-only rendering from the recovered source tree. Stage-2 dropper environment check in Bfesetyyd.onCreate._

The dropper's first action is the emulator check from step 5. It reads the device's build fingerprint and quits if the value contains common emulator or test markers such as `generic`, `vbox` or `test-keys`. The `env check` log line is a useful sandbox signal: when it appears, the sample detected the analysis environment and stopped before showing any malicious behavior.

![Direct code-only rendering from the recovered source tree. Stage-2 Play Protect blackout VPN in Braeoabse.](code_s2_vpn.png)
_Direct code-only rendering from the recovered source tree. Stage-2 Play Protect blackout VPN in Braeoabse._

This is the Play Protect blackout from step 7. The VPN claims all traffic but then limits itself to three apps, the Play Store, Google Play services and Google Services Framework. Their packets enter the tunnel and are never read, so Google's verification checks cannot reach Google's servers while the payload installs. Every other app keeps normal connectivity, so the victim notices nothing. The session name "Network Manager" and the address `10.99.0.1/32` are detection points.

Two steps deserve emphasis. Step 7 is where the victim's own tap enables the Play Protect blackout: the VPN consent dialog is a genuine Android prompt, but the fake update page frames it as part of the update. Step 8 relies on the victim allowing installs from "unknown apps", which the polling loop waits for patiently instead of failing.

In the sandbox, the first launch method, the hard-coded activity `vortex.galactic.yellow.HomeSIM`, failed because that class does not exist in this payload, and the second method (`getLaunchIntentForPackage`) succeeded. The mismatch is a builder configuration error, not an evasion technique.

![Direct code-only rendering from the recovered source tree. Stage-2 payload launch ladder in Bfesetyyd.H0 and D0 (abridged).](code_s2_launch.png)
_Direct code-only rendering from the recovered source tree. Stage-2 payload launch ladder in Bfesetyyd.H0 and D0 (abridged)._

The launch ladder tries progressively more generic ways to start the RAT until one works: a hard-coded screen, the normal launch intent, any main or exported screen, a pending intent, and finally a shell `am start` command. The comments mark which method failed and which succeeded in the sandbox. The ladder exists because Android restricts apps from starting other apps' screens from the background, and each method has a different chance of passing those checks.

## Cryptographic and Staging Protocol

**In plain terms:** BTMOB encrypts almost everything, its code, its strings, its configuration and its logs, but it uses encryption to hide from scanners, not to protect secrets from a determined analyst. Every key is stored inside the app. Anyone who extracts the keys, as this analysis did, can decrypt every layer, and the same keys work on every device infected with this build.

Every layer uses hard-coded secrets, and none performs integrity checking beyond PKCS#5 padding validation. Base64 appears only as an encoding, a way to store binary data as text, and provides no secrecy.

How to read the table: "Construction" describes how each layer is encrypted, and "Security observation" explains what the layer hides and what recovering it gives a defender. Keys are truncated here; full values are in the published decoders.

| Layer | Construction | Security observation |
|---|---|---|
| Stage-2 DEX | AES-256-CBC/PKCS5; key = A⊕B (`adc4d89a…3f2302b1`); IV = asset[0:16] | Key split into two XOR shares in `fill-array-data`; confirmed at runtime |
| Payload container | Header `9e 02`, BE length, padding; AES-256-CBC (key `21e41d68…34e22f2f`); GZIP; ZIP(`base.apk`) | Random padding changes file hashes per build |
| Stage-2 strings | XOR with a 1,024-byte pad, 16-byte window per index | Lure text and reflection field names hidden |
| RAT strings | Repeating-key XOR per call site (StringFog-style) | 5,300 call sites, 2,521 unique strings |
| RAT config | AES-128-CBC; key = PBKDF2-HMAC-SHA1 (65,536 iterations); IV = ASCII constant | Recovers C2 IP, decoy URL, operator token and feature flags |
| RAT assets | Repeating-key XOR with a 128-character token, then Base64, with optional AES | Lure pages and fake lock screens |
| DNS blocklist | XOR `0x2C`, split on `0xA7` | Four anti-fraud and telemetry domains |
| Local logs | Repeating-key XOR with `jkypiisxpuxfllvfb`, then Base64, separated by `[:Q4QL:]` | Readable by responders with the key |

![Frida output from the sandbox showing the AES keys and IVs used at runtime, matching the statically recovered values.](code_crypto_runtime.png)
_Frida output from the sandbox showing the AES keys and IVs used at runtime, matching the statically recovered values._

The figure above is the bridge between static and dynamic analysis. The keys were first recovered by reading the code, then Frida captured the keys the malware actually used while running. The two sets match, which confirms that the static decryption is correct rather than a guess.

## Code Deobfuscation and Reconstruction

**In plain terms:** obfuscation is everything the malware author did to make the code unreadable: encrypted strings, meaningless names and scrambled logic. Deobfuscation reverses that so the real behavior can be read. Each subsection below names one layer, shows the recovered code, and explains how it was undone.

This section reconstructs each loader, staging and obfuscation layer from the decompiled sample. JADX output was used where it was faithful; smali was used as the source of truth where JADX failed, including 29 decompilation errors and the flattened methods. Each reconstruction below keeps the original class and method names. Those names are random strings generated by the builder, so they carry no meaning; they are kept so other analysts can find the same code. Decoders for every layer are published with this analysis so the results can be reproduced.

### Stage 1: The Stub Loader (`Cyomivlkw`)

**In plain terms:** the installed APK contains almost no code. Its one class runs first when the app starts, decrypts a hidden file into real code, and tells Android to use that code instead of its own. From then on the app behaves as the dropper.

![Direct code-only rendering from the recovered source tree. Stage-1 loader in com.mobile.core.service.Cyomivlkw.](code_stage1_loader.png)
_Direct code-only rendering from the recovered source tree. Stage-1 loader in com.mobile.core.service.Cyomivlkw._

The stub hides its key as two 32-byte arrays (`A` and `B`) that are combined with XOR at runtime, and hides the asset name as a character array. `attachBaseContext` runs before any activity, which is why the manifest can name a launcher class that does not exist in `classes.dex`. That class only becomes resolvable after the class-loader swap. In other words, the app's manifest points to a screen that a scanner cannot find in the APK, because that screen is created at runtime from the decrypted code. Where `InMemoryDexClassLoader` succeeds, on Android 8.0 and later, the dropper never touches disk. The fallback writes `codeCacheDir/c.dex`. In the sandbox, Frida captured key `adc4d89a…3f2302b1` and IV `061dc477…27d49eeb`, matching the static reconstruction.

**Why this matters:** static scanners that inspect only `classes.dex` see a 4.7 KB AES routine and nothing else, so detection has to target the loader pattern or the decrypted stage.

### Stage 2: String Table and Payload Container (`Bfesetyyd`)

**In plain terms:** the dropper has two secrets to protect: its text, such as the lure messages, and the RAT it carries. The text is kept in a scrambled table and unscrambled only when needed. The RAT is stored in a custom encrypted file format that has to be decrypted, decompressed and unzipped before it becomes an installable APK.

![Direct code-only rendering from the recovered source tree. Stage-2 string decryptor U() and payload container parser L0().](code_stage2_container.png)
_Direct code-only rendering from the recovered source tree. Stage-2 string decryptor U() and payload container parser L0()._

`U(int)` decrypts 63 strings by XORing each one against a 16-byte window of a 1,024-byte pad, chosen by the string's index. `L0()` reads a custom container: two magic bytes (`9e 02`), a big-endian length, a variable-length random pad, then the IV and ciphertext. The plaintext is GZIP data wrapping a ZIP that holds `base.apk`. The sandbox logged `Installer: base.apk: 6813330B`, the exact size of the statically extracted payload. `x0()` derives a SHA-256 value from the key and the string `xor_layer` but is never called; it is a builder remnant.

The random pad in the container matters for detection. Because its length and content change from build to build, two droppers carrying the same RAT can have different file hashes. Hash-based blocking of the container therefore catches only this exact build, while rules on the container's structure catch the family.

### Stage 3: String Encryption and Filler Tokens (`mb0`, `nb0`, `r0.k`)

**In plain terms:** almost every piece of text in the RAT, from command names to settings keys, is stored scrambled and unscrambled just before use. A string search over the app therefore finds almost nothing useful. Decoding all of them at once is what turned the RAT from unreadable code into a readable list of features.

![Direct code-only rendering from the recovered source tree. Repeating-key XOR string decryption (mb0/nb0) and filler-token stripping (r0.k).](code_stage3_strings.png)
_Direct code-only rendering from the recovered source tree. Repeating-key XOR string decryption (mb0/nb0) and filler-token stripping (r0.k)._

This scheme resembles StringFog, an open-source string-encryption tool for Android. Each of the 5,300 call sites passes its own ciphertext and key to `mb0.a`, which repeats the key across the data. JADX inlined most call sites, but enum initializers such as the legacy command enum `adventurehxdiwrw$c` had to be decoded from smali by pairing each pair of `fill-array-data` payloads with the following `invoke-static mb0->a`. Constant strings such as command names and PBKDF2 inputs are also split by the filler token `jkypiisxpuxfllvfb`, which `r0.k` removes at runtime. For example, a command name is stored with the token inserted in the middle, so searching the code for the real name returns nothing until the token is stripped.

### Stage 3: Configuration Decryption (`ly`)

**In plain terms:** the builder writes the operator's settings, such as the server address and enabled features, into the app as an encrypted blob. The password for that blob is also inside the app, so decrypting it recovers the operator's configuration without ever contacting the server.

![Direct code-only rendering from the recovered source tree. AES-128-CBC configuration decryption with a PBKDF2-derived key in ly.](code_stage3_config.png)
_Direct code-only rendering from the recovered source tree. AES-128-CBC configuration decryption with a PBKDF2-derived key in ly._

PBKDF2 with 65,536 iterations is designed to slow down password guessing. Here it adds nothing, because the password is not guessed; it is read from the code. The configuration key is derived with PBKDF2-HMAC-SHA1 from password `4814780584699673` and salt `2894356330652558` over 65,536 iterations, producing `e6e3a0f5348bede40a0f3823529d4363`. The IV is the ASCII string `2230209522049090`. All three inputs are stored with the filler token embedded. Decryption yields:

| Field | Decrypted value |
|---|---|
| `trafficnuuxtyzbdfq` | `200.9.154.200<` (C2 list, `<`-separated) |
| `maplejizpjdlkf` | `https://autopecasmolina[.]com/coleta/index.html` |
| `knightkoapforq` | Operator token sent in the check-in |
| `legendkxgiide` | Feature-flag matrix |

The runtime key and IV observed with Frida matched these values.

In the table, the field names are builder-generated and meaningless; the right-hand column is what matters. The first field is the C2 server list, the second is the website shown inside the RAT as a decoy, the third identifies the operator's account to the C2, and the fourth decides which features this build turns on.

### Stage 3: Control-Flow Flattening

**In plain terms:** normal code runs top to bottom. Flattened code is chopped into numbered pieces inside a loop, and a hidden counter decides which piece runs next. The logic is unchanged, but a reader sees a large loop of unrelated fragments. Because the counter is calculated the same way every time, the original order can be rebuilt without running the app.

![Direct code-only rendering from the recovered source tree. Control-flow flattening in tempestupkrhi using hashCode() dispatch over opaque strings.](code_stage3_flattening.png)
_Direct code-only rendering from the recovered source tree. Control-flow flattening in tempestupkrhi using hashCode() dispatch over opaque strings._

Configuration getters and many utility methods replace straight-line code with a `while (true)` loop that switches on `String.hashCode()` of opaque Arabic-script strings XORed with constants. `hashCode()` is deterministic, so every case can be resolved offline. For the getters, each method has exactly one reachable `return`, which gives the constant directly. This is how values such as the C2 path `/yaarsa/private/`, the family token `btmob` and the emulator-check flag were recovered.

### Stage 3: Assets, Logs and the DNS Blocklist

**In plain terms:** three more things are scrambled: the fake web pages the RAT shows victims, the logs it keeps of what the victim types and views, and the list of banking domains it blocks. Each uses a fixed key, so each can be read by an analyst or an incident responder.

![Direct code-only rendering from the recovered source tree. Asset decoding (r0.F0), local log encoding (r0.j) and DNS blocklist decoding (cpuegxb9l).](code_stage3_decoders.png)
_Direct code-only rendering from the recovered source tree. Asset decoding (r0.F0), local log encoding (r0.j) and DNS blocklist decoding (cpuegxb9l)._

Assets are XORed with a 128-character token recovered by known-plaintext attack against `<!DOCTYPE`. A known-plaintext attack works because every HTML page starts with the same text, `<!DOCTYPE`. XORing the encrypted bytes with that known text reveals the key, which then decrypts the rest of every asset. The result is either HTML, Base64-encoded HTML, or a further AES layer for the device-specific accessibility lures and the fake lock screens (`1.bt` pattern, `2.bt` PIN, `3.bt` password). Local activity logs use repeating-key XOR with `jkypiisxpuxfllvfb`, then Base64, one record per entry, separated by `[:Q4QL:]`. Of the three `xor-int` instructions in `r0.j`, two belong to the flattening dispatcher. The published log decoder was validated against the real keystroke log pulled from the sandbox. The DNS blocklist is XORed with `0x2C` and split on byte `0xA7`.

**Why this matters:** the log format and key are fixed in this build, so responders can decode an infected device's keystroke, URL and notification logs and establish exactly what was exposed.

## Sample Metadata

The chain's three stages are summarized below.

| Property | Stage 1 (dropper stub) | Stage 3 (BTMOB RAT) |
|---|---|---|
| SHA-256 | `14a570f6…683c2265` | `ae344795…97481d01` |
| Package | `com.pulsefcw.coralexq` | `com.camel.corp.universalcopy` |
| Label | Mercado Coletas | Mercado Coletas |
| Version | 9.2.728 (127575042) | 92.16.151 saddleuje (9216151) |
| SDK | min 26, target 35 | min 14, target 34 |
| Size | 6,613,446 bytes | 6,813,330 bytes |
| DEX | 1 (4,760 bytes) | 17, no native libraries |
| Entry point | `Cyomivlkw` (Application) | `r91j5rgfxf` via aliases `A1`/`A2` |

Two rows are worth explaining. "SDK" gives the oldest Android version the app installs on (min) and the version it was built for (target); the RAT's target of 34 is Android 14. "Entry point" is the first code that runs: for the stub it is the Application class that unpacks the dropper, and for the RAT it is an activity reached through launcher aliases, alternate app icons and names the RAT can switch between.

The decrypted stage-2 DEX is 57,844 bytes with SHA-256 `34bca8c886acffe48fde7c6037337eee0b5cab353b06143945e45da4dae11ed6`.

Both APKs are signed with the same certificate, `CN=np, OU=np, O=np, L=南京, ST=江苏, C=中国`, SHA-256 fingerprint `492682F877607EE99DF2DDD2BD5953FD727BDF6E19D397DE9DBBAFD582BCAD75`, valid until the year 3020. This certificate is consistent with the default key of a widely used APK-editing tool. It is a tooling fingerprint and does not establish attribution.

## Command and Control Infrastructure

**In plain terms:** the RAT talks to its operator in two ways. A simple, unencrypted web request repeatedly checks whether the server is reachable and registers the device. Once connected, a WebSocket, a connection that stays open in both directions, carries live commands and results. The unencrypted probe is the easiest part for defenders to spot on the network.

The RAT uses cleartext HTTP for reachability probing and check-in, then a WebSocket channel for live control. The details below are limited to what supports detection and blocking. Message schemas and server response handling were not reconstructed, and the C2 was not emulated, so only the probe was observed dynamically.

| Channel | Observed implementation |
|---|---|
| Primary C2 | `200.9.154.200`, decrypted from the AES configuration (statically recovered) |
| HTTP probe | `HEAD /yaarsa/private/yarsap_80541.php`, stock Dalvik User-Agent, about every 22 seconds (observed) |
| Check-in | `POST` to the same path, form-encoded body beginning `&user_email=` (static) |
| Error endpoint | `/yaarsa/private/log_error.php` (static) |
| Live control | OkHttp WebSocket, default `ws://<c2>:8080/`; JSON records tagged `Slr_client` (static) |
| Re-homing | `red` command and `red_ip`/`red_e`/`red_k` preferences (static) |
| Decoy front-end | `https://autopecasmolina[.]com/coleta/index.html` in the RAT's WebView (static) |
| IP discovery | `api.ipify.org`, `icanhazip.com`, `ifconfig.me`, `checkip.amazonaws.com` (static) |

![Runtime evidence from the isolated sandbox. The RAT's first HTTP probe to the C2 path and the probe cadence, captured by the record-only sink.](code_ev_beacon.png)
_Runtime evidence from the isolated sandbox. The RAT's first HTTP probe to the C2 path and the probe cadence, captured by the record-only sink._

The capture shows what the probe looks like on the wire: a `HEAD` request with the stock Android Dalvik User-Agent and a `Host` header naming the C2 IP. The timestamps below it show the roughly 22-second interval, which makes the beacon easy to spot in proxy or firewall logs. The traffic was redirected to a local recorder, so it never reached the real server.

The path `/yaarsa/private/yarsap_80541.php` matches earlier public BTMOB reporting, which makes the URI a durable family-level network signature even when the IP rotates.

## Execution Architecture

**In plain terms:** an Android app is made of parts that the system starts for different reasons: screens (activities), background tasks (services), listeners for system events (receivers) and scheduled jobs. BTMOB spreads its functions across many such parts, so that if one is stopped another can restart it. The table lists each part, what starts it, and what it does.

The RAT splits its work across an entry activity, a setup flow, an accessibility service that acts as the control plane, and several foreground services. Execution begins when the dropper launches `r91j5rgfxf`. The RAT has no `LAUNCHER` entry of its own, so after setup it is reachable only through its services, receivers and the accessibility binding.

### Component Roles and Triggers

| Mode or component | Trigger | Behavior |
|---|---|---|
| `r91j5rgfxf` | Launched by dropper | Requests VPN consent in a loop, then opens `Splasher` |
| `willowgqjcwbma` | First run | Fake "Serviço de Acessibilidade" page tailored by device maker |
| `yachtingihthnvjagimfv` | Accessibility enabled; system re-binds after unlock | Keylogging, credential capture, auto-clicks, anti-removal, remote control |
| `adventurehxdiwrw` | Accessibility connect, boot, alarms, jobs | Main RAT service (FGS 159); C2 client lifecycle |
| `jys5ep.bpqo4h7b3` | Launch, boot, provider init | DNS-filter VPN with blank notification (FGS 1001) |
| `mysteryobsolnz` | Accessibility connect, screen wake | Transparent `showWhenLocked` trampoline; wakelock `App:IncomingCall` |
| `oasisgrklzgzib` | Setup | Decoy WebView; emulator check |
| `Msss` | Device idle or charging | DreamService set as the system screensaver |
| `zipperyeffpsuckxt` | Every 15 minutes | Keep-alive job restarting services |

![Fake Portuguese accessibility page from willowgqjcwbma pushing the victim to enable the RAT.](06_rat_accessibility_lure.png){: w="320" }
_Fake Portuguese accessibility page from willowgqjcwbma pushing the victim to enable the RAT._

![Direct code-only rendering from the recovered source tree. Transparent wake trampoline activity mysteryobsolnz.](code_s3_trampoline.png)
_Direct code-only rendering from the recovered source tree. Transparent wake trampoline activity mysteryobsolnz._

The trampoline is an invisible screen that opens over the lock screen, wakes the display for three seconds under a wake lock named like a phone call (`App:IncomingCall`), starts the C2 client, and closes. It also creates the bot ID on first run. This is the activity that occasionally covered the PIN entry screen in the sandbox.

This architecture gives defenders several independent footholds. The accessibility component, both VPN session names, the screensaver component and the preference files each identify an infection even if one artifact is cleaned.

## ADB Assessment and Session-Based Installation

BTMOB v4.6 does not use ADB at any point. Installation is handled entirely on the device by the stage-2 dropper.

**In plain terms:** Android 13 and later block sideloaded apps from receiving accessibility access, a protection called restricted settings. Apps installed the way app stores install them, through a `PackageInstaller` session, are not treated as sideloaded. The dropper installs the RAT with that store-style method, so when the RAT later asks for accessibility, Android shows the normal toggle instead of the "Restricted setting" block. The steps are:

1. The dropper decrypts the payload to `cache/package_install.apk`.
2. It creates a `PackageInstaller` session in full-install mode with install reason "user".
3. On Android 12 and later it sets `requireUserAction`, and on Android 14 and later it declares the store package source.
4. It streams the APK into the session as `base.apk` and commits with a broadcast receiver as the callback.
5. `Nagkzbddm` receives `STATUS_PENDING_USER_ACTION` and launches the system confirmation.
6. On `STATUS_FAILURE_ABORTED` the dropper retries up to 50 times.
7. On success it records the installed package as `ik` in its preferences and deletes the cached APK.

![Direct code-only rendering from the recovered source tree. Session-based installation of the RAT in Bfesetyyd.T().](code_s2_session.png)
_Direct code-only rendering from the recovered source tree. Session-based installation of the RAT in Bfesetyyd.T()._

The figure shows the install call itself. Two parameters carry the bypass: the install reason marks the installation as user-initiated, and on Android 14 the package source is declared as a store. Android records that source with the installed app and uses it when deciding whether restricted settings apply.

![Runtime evidence from the isolated sandbox. Dropper logcat output covering the environment check, session commit, install confirmation and RAT launch.](code_ev_logcat.png)
_Runtime evidence from the isolated sandbox. Dropper logcat output covering the environment check, session commit, install confirmation and RAT launch._

The log above follows the same flow at runtime. The first two lines show the environment check stopping the dropper on an unmasked emulator. The rest, from a masked run, shows the 6,813,330-byte payload, the session commit, the system confirmation, `INSTALL_SUCCEEDED`, and the successful second launch method.

![Android 14 full-control dialog for the RAT: the toggle was available with no restricted-settings block.](08_a11y_full_control_dialog.png){: w="320" }
_Android 14 full-control dialog for the RAT: the toggle was available with no restricted-settings block._

The screenshot above is the practical result. On a sideloaded app, Android 14 would grey out this toggle and show a "Restricted setting" message. Here the victim sees the standard full-control warning and can enable the RAT with one tap.

### ADB Privileges and Infrastructure Notes

| Infrastructure | Role | Research snapshot |
|---|---|---|
| `200.9.154.200` | BTMOB C2 | Recovered from configuration; HTTP probe observed in sandbox; history not researched |
| `autopecasmolina[.]com` | Decoy WebView host | Hard-coded; live content not fetched |
| `*.dnofd.com`, `caixa.gastecnologia.com.br` | Sinkholed by the RAT's DNS VPN | Banking anti-fraud and telemetry endpoints; `dnofd.com` vendor not attributed |

Neither stage requests or uses debugging privileges. On a victim device where ADB is already enabled, anyone with ADB access could reach the same data as the RAT, but that exposure is independent of the malware.

### Device Profiling and File Transfer

The RAT derives a device ID from an MD5 hash over the lengths of twelve `Build` fields plus a random suffix, so no permission is needed. Its profile record includes build and patch level, network and Wi-Fi details, carrier, display, locale, storage, battery and lock state. File transfer is handled by the `file`, `fetch`, `srh` and `upload` commands, enabled by `MANAGE_EXTERNAL_STORAGE`, which the accessibility service granted to itself in the sandbox.

## Technical Analysis

### Loader and Command Channels

**In plain terms:** the RAT accepts commands in two formats: a current JSON format over the WebSocket and an older text format inherited from SpySolr. Each command name is routed to the code that carries it out.

The RAT uses two command paths. The primary dispatcher in `e0$a.J` routes 31 commands received over WebSocket as `com` records. A legacy dispatcher in `e0.e` accepts `[>SKT<]`-delimited strings mapped to an enum of 18 commands. JSON records also use top-level types `join`, `connected`, `stop`, `proxy` and `Unauthorized access`. While connected, the RAT holds a partial wake lock.

**Why this matters:** the legacy channel shows the SpySolr heritage, and the dual dispatcher explains why some command names in this build are inert. They are wired to features this build has no permissions for.

### Accessibility-Based Device Control

**In plain terms:** accessibility access lets an app see everything on the screen and act as the user's finger. BTMOB uses it to read what the victim types, watch the lock screen to capture the unlock code, press "Allow" on its own permission prompts, and close any screen the victim opens to remove it. In the table, the "Command" column is the operator command, or the trigger for automatic behavior, and "Handler" is the class that implements it.

The accessibility configuration (`sundownoclbogoervy.xml`) requests all event types, window content, view IDs, gestures, screenshots and key filtering. It also declares `isAccessibilityTool="true"`.

![Direct code-only rendering from the recovered source tree. Accessibility service configuration sundownoclbogoervy.xml.](code_s3_a11yconfig.png)
_Direct code-only rendering from the recovered source tree. Accessibility service configuration sundownoclbogoervy.xml._

Each attribute in the configuration grants a capability: `typeAllMask` receives every screen event, `canRetrieveWindowContent` reads on-screen text, `canPerformGestures` taps and swipes, `canRequestFilterKeyEvents` sees key presses, and `canTakeScreenshot` captures the screen. `isAccessibilityTool="true"` claims the app is a genuine assistive tool, which affects how some Android versions present and restrict it. A legitimate assistive app rarely needs all of these at once, so this combination is itself a strong indicator.

| Command | Handler | Action |
|---|---|---|
| (default on) | `yachtingihthnvjagimfv.t` | Logs `package \| event \| text` for every app to `files/cache/Ks/<date>.bin` |
| (unlock events) | `Q`, `M` | Captures PIN, pattern or password from SystemUI view IDs; stores `mob_lck` |
| `screen` | `e0$a.B` | Gestures, navigation, keyboard, volume, black-screen block, snapshots |
| `ject`, `lject`, `upload` | `s0` | HTML injection overlays when a target app comes to the foreground |
| `bc` | `nobleudfdqdgancwdzp` | Fake notifications with spoofed app icons |
| `blker` | `q` | Blocks or redirects apps and calls |
| `lock` | `marketwscytkmbwza` | Custom lock screen with operator PIN and message |
| (setup) | `s`, `Splasher` | Clicks "Allow" in permission dialogs across AOSP, Samsung, Huawei and MIUI |

![Runtime evidence from the isolated sandbox. The RAT's preference file after unlocking with the dummy PIN 1357, showing the stolen credential in plaintext.](code_ev_prefs.png)
_Runtime evidence from the isolated sandbox. The RAT's preference file after unlocking with the dummy PIN 1357, showing the stolen credential in plaintext._

The preference file above is the forensic proof of lock-screen theft. `mob_lck` holds the captured credential, `pi:1357:E`, where `pi` marks a PIN and `1357` is the dummy PIN typed in the sandbox. `pt_mp` stores the screen coordinates of the PIN keys the victim tapped, and `ID` is the bot identifier. Because the file is plaintext, responders with a device extraction can confirm exactly which unlock credential was exposed.

In the sandbox the service auto-granted notification and all-files access, set its DreamService as the screensaver, whitelisted itself from battery optimization, and switched its launcher alias to one with an invisible zero-width label.

**Why this matters:** after a single accessibility grant, the victim stops being the one making decisions on the device. Every later permission prompt and removal attempt is handled by the malware.

### Defense Evasion

**In plain terms:** defense evasion covers every technique that keeps the malware from being noticed, analyzed or removed. BTMOB works against three audiences at once: security tools (packing, emulator checks, Play Protect blackout), the bank (DNS sinkhole) and the victim (hidden icons, blank notifications, blocked removal).

Banking apps commonly include anti-fraud components that report device signals, such as signs of remote control, to the bank's servers. The DNS sinkhole makes those servers' domain names appear not to exist, so the reports never arrive and the bank loses visibility into the compromised device.

- **Packing and in-memory loading:** stage 2 never touches disk.
- **Emulator detection:** in both the dropper and the RAT, confirmed when the Build fields were not masked.
- **Play Protect blackout:** the dropper's VPN cuts off Google's security apps during installation.
- **Anti-fraud DNS sinkhole:** the RAT's VPN returns NXDOMAIN for four banking anti-fraud and telemetry domains, resets DNS over TCP and DNS over TLS so lookups fall back to UDP, and answers ICMP echo locally. The sandbox received a locally generated NXDOMAIN (flags `0x8183`) for `caixa.gastecnologia.com.br`. The IPv6 branch is inverted, a bug that forwards blocked names and blocks everything else.
- **Anti-removal:** removal wording in Arabic, English, Turkish, Chinese, Spanish and Portuguese triggers BACK then HOME. Opening the RAT's App info page or its accessibility page returned to the home screen in the sandbox.
- **Hiding:** no launcher entry, an alias swap to an invisible label, disguise aliases ("SIM", "Wallpaper", "WI-FI", "Play Store"), and blank or suppressed notifications.
- **Obfuscation:** string encryption, control-flow flattening, decoy packages and Cyrillic homoglyphs with invisible characters in lure text.

![Direct code-only rendering from the recovered source tree. Stage-3 DNS-filter VPN configuration and packet handling in jys5ep.bpqo4h7b3.](code_s3_dnsvpn.png)
_Direct code-only rendering from the recovered source tree. Stage-3 DNS-filter VPN configuration and packet handling in jys5ep.bpqo4h7b3._

Unlike the dropper's VPN, this one captures only DNS. It routes just three public DNS server addresses into the tunnel, so ordinary traffic is untouched. Inside the tunnel, each UDP DNS query is checked against the decrypted blocklist: blocked names get a fake "does not exist" answer, and the rest are forwarded. DNS over TCP and DNS over TLS are reset so apps fall back to the UDP path the RAT can inspect. The "Link Guard" session name and the `198.18.161.100/24` address are detection points.

![Runtime evidence from the isolated sandbox. A query for a blocklisted bank anti-fraud domain answered locally with NXDOMAIN by the RAT's VPN.](code_ev_nxdomain.png)
_Runtime evidence from the isolated sandbox. A query for a blocklisted bank anti-fraud domain answered locally with NXDOMAIN by the RAT's VPN._

The hex dump confirms the sinkhole at runtime. A query for `caixa.gastecnologia.com.br` sent through the VPN came back immediately with flags `0x8183`, a standard response with result code 3 (NXDOMAIN). The answer was generated on the device, because the sandbox firewall blocked all real outbound DNS.

![Direct code-only rendering from the recovered source tree. Anti-removal logic in the accessibility service (simplified reconstruction).](code_s3_antiremoval.png)
_Direct code-only rendering from the recovered source tree. Anti-removal logic in the accessibility service (simplified reconstruction)._

The anti-removal check combines three conditions: the screen mentions the RAT's name, the foreground app is a settings, installer, security or vendor management app, and the screen shows a removal word in the device's language. When all match, or when the system uninstall screen or the accessibility settings page opens, the service presses Back and then Home. The victim's attempt to remove the app ends on the home screen before any button can be tapped.

**Why this matters:** the DNS sinkhole goes beyond hiding. It weakens the bank's own fraud detection on a device the operator controls.

### Persistence

**In plain terms:** persistence is how the malware keeps running after the phone restarts, the app is killed, or the victim tries to remove a piece of it. BTMOB layers many independent restart mechanisms, so stopping one is not enough.

- **Accessibility re-binding:** after reboot and first unlock, the system restarted the whole RAT stack through the accessibility binding, with no user action.
- **Foreground service restart:** after one process death, which in the sandbox was caused by instrumentation, the main service restarted within a second.
- **Boot and event receivers:** boot, quick-boot and shutdown broadcasts, package replacement, airplane-mode, battery and power events.
- **Scheduled work:** an "AppAlarm" alarm every 60 seconds, and a persisted JobScheduler job (ID 87) every 15 minutes.
- **Process-start hook:** a ContentProvider starts the VPN whenever the process starts.
- **Settings-level persistence:** a battery-optimization exemption and the DreamService screensaver.
- **VPN watchdog:** re-prompts for consent every 10 seconds if revoked, and rebuilds the tunnel when the network changes (observed).

![Direct code-only rendering from the recovered source tree. JobScheduler keep-alive, 60-second alarm and process-start ContentProvider.](code_s3_persistence.png)
_Direct code-only rendering from the recovered source tree. JobScheduler keep-alive, 60-second alarm and process-start ContentProvider._

The figure shows three of the restart mechanisms. The job (ID 87) is marked as persisted, so Android keeps it across reboots, and runs every 15 minutes with no charging or idle requirement. The alarm fires every 60 seconds and is allowed to run even in battery-saving idle mode. The ContentProvider runs automatically whenever Android starts the app's process, which restarts the DNS VPN before any other app code runs.

**Why this matters:** on devices with a lock screen, nothing runs before the first unlock after boot, but the accessibility binding is the dominant restart vector. Disabling accessibility is therefore central to containment.

### Device Profiling and Arbitrary Shell Execution

**In plain terms:** beyond controlling the phone's screen, the operator can run system commands on it and use it to connect to other machines on the same network. The phone's permissions limit what those commands can reach, since there is no root, but its network position can still be valuable on corporate Wi-Fi.

The `trm` command opens a persistent `sh` process, `g8`, under the app's own UID. No root is used; root is only probed with `su -c id`. Each command is followed by an echo of a `___CMD_END___<timestamp>` marker so the RAT knows where the output ends, and the output is returned to the operator. The dropper separately runs `am start` through `sh` as a launch fallback. The `net` command opens SSH sessions (bundled JSch with `StrictHostKeyChecking=no`) or Telnet sessions to operator-supplied hosts and credentials, turning the phone into a pivot.

![Direct code-only rendering from the recovered source tree. Persistent shell wrapper g8 and the bot-ID fingerprint in r0.g().](code_s3_shell.png)
_Direct code-only rendering from the recovered source tree. Persistent shell wrapper g8 and the bot-ID fingerprint in r0.g()._

The upper part of the figure is the shell wrapper behind the `trm` command. It keeps one `sh` process open and uses a unique end marker to know where each command's output stops. The lower part builds the bot ID from the lengths of twelve device build properties, hashed with MD5. That ID needs no permissions, which is why it appears in the preference file even before setup completes.

**Why this matters:** on corporate Wi-Fi, an infected phone becomes an internal SSH and Telnet client and, through the `proxy` service, a network relay.

### Capabilities of the BTMOB RAT Stage

The table lists the operator commands found in the code. A command being present does not mean it works in this build: several depend on Android permissions that this build never requests, and they are marked as non-functional.

| Command | Implementation |
|---|---|
| `trm` | Interactive shell as app UID (`g8`) |
| `net` | SSH (JSch) or Telnet client (`qa0`, `ae0`) |
| `DDS` | HTTP flood engine (`mg`) with up to seven modes |
| `proxy` | On-device proxy server (`gravityqsqvbjlyqk`) |
| `file`, `fetch`, `srh`, `upload` | File browse, exfiltration, search, upload |
| `clip` | Clipboard read and set |
| `scread` | Screen streaming via MediaProjection |
| `brows` | Hidden browser and URL keyword tracking |
| `update` | Download and install an update |
| `red` | Move the bot to a new C2 |
| `miner` | XMRig control; non-functional because `libxmrig.so` is absent |
| `mic`, `loc`, `calf`, SMS, contacts, camera | Present in code; non-functional because the build does not declare the required permissions |

## Why BTMOB v4.6 Matters

- **Install-time defense evasion:** cutting off Play Store and GMS with a scoped VPN during installation is a targeted counter to cloud-based app verification.
- **Restricted settings bypass:** session installs with a store package source keep the accessibility toggle available on Android 14.
- **Anti-fraud interference:** a persistent VPN sinkholes bank telemetry at the DNS layer, which weakens risk-based fraud controls.
- **Credential theft at the lock screen:** stolen PINs enable remote unlock and on-device fraud.
- **Self-administration:** after one accessibility grant, the malware handles every later prompt itself.
- **Quiet presence:** a blank notification and a suppressed one meet Android's foreground-service rules while hiding the RAT.
- **Layered packing:** three crypto layers and a manifest bomb keep static scanners on the outer stub.
- **Beyond banking:** shell, SSH and Telnet pivoting, DoS and proxy features expose corporate networks and third parties.
- **Forensic durability:** plaintext credential storage and residual settings let responders prove compromise, even after removal.

## Detection and Indicators of Compromise

Use the file indicators for retrospective hunting, the device indicators for MDM and mobile threat defense queries, and the network indicators for perimeter blocking. Treat the shared signing certificate as low confidence on its own.

### File-Based Indicators

| Indicator | Type |
|---|---|
| `14a570f6056609dfa0fbdc53f756c26fd9287622412dd165a28340fb683c2265` | SHA-256, stage-1 APK |
| `138ff50eaa1d37fd8d709f87329c4fb24ee0cacf9b4f61c523243237ba9af2df` | SHA-256, stage-1 `classes.dex` |
| `7a5cb7552fc2af73df75f66abe30d2d37172a6dea6b4132b41f4ab013e92677c` | SHA-256, encrypted stage-2 asset |
| `34bca8c886acffe48fde7c6037337eee0b5cab353b06143945e45da4dae11ed6` | SHA-256, decrypted stage-2 DEX |
| `fc1f7ffc3d6b2bf00c0207474ad3e190f84d852b6002f7cb01ad5ff76deb8756` | SHA-256, encrypted payload container |
| `ae3447953d83d8d8b4b1d6c2ba3936b872e1e6ffa3fadb36c0f10cec97481d01` | SHA-256, BTMOB v4.6 APK |
| `492682F877607EE99DF2DDD2BD5953FD727BDF6E19D397DE9DBBAFD582BCAD75` | Signing certificate SHA-256 |

### Device and Runtime Indicators

| Indicator | Purpose or behavior |
|---|---|
| `com.pulsefcw.coralexq` | Dropper package |
| `com.camel.corp.universalcopy` | BTMOB RAT package |
| `…/yachtingihthnvjagimfv` | Accessibility service component |
| `…/Msss` in `screensaver_components` | Persistence; survives uninstall |
| VPN session "Network Manager", `10.99.0.1/32` | Dropper Play Protect blackout VPN |
| VPN session "Link Guard", `198.18.161.100/24`, `fd12:5754:c506:5b7d::1/64` | RAT DNS-filter VPN |
| Notification channels `net_guard`, `ch_budbygo1`, `App Updates`, `Importants` | Dropper and RAT notifications |
| `shared_prefs/com.camel.corp.universalcopy.xml` key `mob_lck` | Stolen unlock credential (plaintext) |
| `shared_prefs/com.mobile.core.service.Bfesetyyd.xml` key `ik` | Links dropper to payload |
| `files/cache/{Ks,Bl,Va,Nf,Ac,Ar}/<date>.bin` | Encoded activity logs |
| Wakelock tag `App:IncomingCall` | Trampoline activity |

### Network Indicators

| Indicator | Role |
|---|---|
| `200.9.154.200` | C2 |
| `/yaarsa/private/yarsap_80541.php` | Probe and check-in URI |
| `/yaarsa/private/log_error.php` | Error endpoint |
| TCP 8080 | Default WebSocket C2 |
| `autopecasmolina[.]com` | Decoy WebView host |

### Recommended Response Actions

1. Isolate the device in airplane mode or on a quarantined network before any other step.
2. Do not attempt removal from the on-device Settings UI, because the RAT dismisses those screens.
3. Collect evidence first: package list, `dumpsys` (accessibility, connectivity, notification, deviceidle, usagestats), settings, and the app data directories where a full extraction is possible.
4. Remove both packages over ADB: `adb uninstall com.camel.corp.universalcopy`, then `adb uninstall com.pulsefcw.coralexq`. This was validated in the sandbox.
5. Where ADB is unavailable, boot into safe mode to disable third-party accessibility services, then uninstall.
6. Clear the residual `screensaver_components` value.
7. Change the device unlock PIN, pattern or password.
8. Reset credentials for any banking, email or corporate app used on the device, and review MFA enrollments.
9. Decode the device's keystroke and URL logs to scope what was exposed.
10. Block `200.9.154.200` and the `/yaarsa/private/` URI at the perimeter, and hunt for other devices beaconing to them.
11. Treat the device as fully compromised, and prefer a factory reset for high-risk users.

## YARA Rules

YARA is a pattern-matching language used to identify malware files by distinctive strings and byte sequences. The rules below target the stub loader, the decrypted dropper, plaintext markers in the RAT's DEX files, and the manifest padding. They were compiled and tested against the analyzed artifacts: each stage matched its rule, and there were no hits on a small benign corpus of Android SDK DEX files. Test against a larger corpus before deployment. Strings that are XOR-encrypted in this build, such as `Slr_client` and `yarsap_80541`, are deliberately not used.

```yara
/*
  BTMOB RAT v4.6 chain: YARA rules
  Author: Kh4lifa0x
  Built from sample 14a570f6056609dfa0fbdc53f756c26fd9287622412dd165a28340fb683c2265 (2026-12-16).
  Plaintext presence of every string was verified against the raw DEX files.
  Scan targets: APK (zip) and extracted DEX files. Stage-2 rule targets decrypted DEX / memory dumps.
*/


rule BTMOB_v46_Stage1_StubPacker
{
  meta:
    description = "BTMOB v4.6 dropper stub: AES-decrypts an asset and swaps LoadedApk.mClassLoader (exact key shares)"
    author = "Kh4lifa0x"
    sample = "138ff50eaa1d37fd8d709f87329c4fb24ee0cacf9b4f61c523243237ba9af2df"
    confidence = "high (exact build); re-keyed builds need the generic rule"
  strings:
    $keyA = { 29 21 16 77 A4 07 85 91 5D E9 28 77 79 08 37 9E 91 92 6C F8 BB 6A 5F D5 71 2C A4 DB 2A 3D 24 1D }
    $keyB = { 84 E5 CE ED D5 EB DD DE 12 89 79 0F 56 82 E4 EE 12 49 43 6D E1 9E A1 29 A5 D3 21 7C 15 1E 26 AC }
    $s1 = "InMemoryDexClassLoader"
    $s2 = "mPackageInfo"
    $s3 = "mClassLoader"
    $s4 = "AES/CBC/PKCS5Padding"
  condition:
    uint32(0) == 0x0A786564 and all of ($s*) and $keyA and $keyB
}

rule BTMOB_Generic_StubPacker_ClassLoaderSwap
{
  meta:
    description = "Tiny DEX that decrypts an asset with AES-CBC and hot-swaps the app class loader (BTMOB-style shell)"
    author = "Kh4lifa0x"
    confidence = "medium: generic packer behaviour"
  strings:
    $s1 = "InMemoryDexClassLoader"
    $s2 = "mPackageInfo"
    $s3 = "mClassLoader"
    $s4 = "currentActivityThread"
    $s5 = "AES/CBC/PKCS5Padding"
    $s6 = "attachBaseContext"
    $s7 = "getAssets"
  condition:
    uint32(0) == 0x0A786564 and filesize < 20KB and all of them
}

rule BTMOB_v46_Stage2_SessionDropper
{
  meta:
    description = "BTMOB v4.6 stage-2 session dropper with Play/GMS VPN blackout (decrypted DEX or memory)"
    author = "Kh4lifa0x"
    sample = "34bca8c886acffe48fde7c6037337eee0b5cab353b06143945e45da4dae11ed6"
  strings:
    $vpn1 = "addAllowedApplication"
    $vpn2 = "com.android.vending"
    $vpn3 = "com.google.android.gms"
    $vpn4 = "com.google.android.gsf"
    $ins1 = "PackageInstaller$Session"
    $ins2 = "base.apk"
    $log1 = "checkInner"
    $log2 = "PRE-WARM"
    $log3 = "xor_layer"
    $log4 = "Network Manager"
  condition:
    uint32(0) == 0x0A786564 and all of ($vpn*) and all of ($ins*) and 2 of ($log*)
}

rule BTMOB_v46_RAT_PlaintextMarkers
{
  meta:
    description = "BTMOB RAT v4.6 payload DEX: plaintext config/protocol markers"
    author = "Kh4lifa0x"
    sample = "ae3447953d83d8d8b4b1d6c2ba3936b872e1e6ffa3fadb36c0f10cec97481d01"
    note = "Slr_client, yarsap_80541, [>SKT<] are XOR-encrypted in this build; do not rely on them for file scanning"
  strings:
    $m1 = "/yaarsa/private/"
    $m2 = "BT-v4.6"
    $m3 = "[:Q4QL:]"
    $m4 = "jkypiisxpuxfllvfb"
    $v1 = "Link Guard"
    $v2 = "Rede protegida"
    $v3 = "ch_budbygo1"
  condition:
    uint32(0) == 0x0A786564 and (2 of ($m*) or (1 of ($m*) and 2 of ($v*)))
}

rule BTMOB_APK_ManifestBomb
{
  meta:
    description = "APK whose AndroidManifest.xml local header claims >20 MB uncompressed (anti-analysis padding)"
    author = "Kh4lifa0x"
    confidence = "low-medium: generic packer trait; combine with other signals"
  strings:
    $lfh = { 50 4B 03 04 [22] 13 00 [2] 41 6E 64 72 6F 69 64 4D 61 6E 69 66 65 73 74 2E 78 6D 6C }   // name len 19 = "AndroidManifest.xml"
  condition:
    uint32(0) == 0x04034B50 and
    for any i in (1..#lfh) : ( uint32(@lfh[i] + 22) > 20000000 )
}
```

## FAQ

### What is BTMOB v4.6?

It is a build of the BTMOB Android RAT, identified in code as `BT-v4.6` and delivered through a packed stub and an in-memory session dropper posing as a Mercado Livre-branded Google Play update.

### Does BTMOB v4.6 spread over ADB?

No. None of the three stages contains ADB functionality, and dynamic analysis observed none. Installation happens on the device through a `PackageInstaller` session.

### How does it avoid Play Protect?

During installation the dropper routes only Google Play, Google Play services and Google Services Framework traffic into a VPN tunnel that it never reads, so those apps cannot reach Google while the payload installs.

### How does it persist?

Mainly through the enabled accessibility service, which the system re-binds after each unlock. It is backed by foreground services, boot and event receivers, a 60-second alarm, a 15-minute job, a VPN watchdog and a screensaver component.

### What are the strongest detection signals?

The `/yaarsa/private/yarsap_80541.php` URI, the VPN restricted to Play Store, GMS and GSF, the "Link Guard" VPN with `198.18.161.100/24`, the accessibility component `yachtingihthnvjagimfv`, and `screensaver_components` pointing to `com.camel.corp.universalcopy`.

## Conclusion

BTMOB v4.6 shows a commodity Android RAT adopting install-time evasion that targets the platform's own defenses. The chain packs its dropper in memory, cuts off Google's security apps with a narrowly scoped VPN, and installs through a session that keeps accessibility within reach on current Android versions.

The analyzed build extends earlier BTMOB reporting while keeping its family markers, including the `/yaarsa/private/` C2 path, WebSocket control on port 8080 and the SpySolr-derived `Slr_client` protocol tag. New in this build are the Play Protect blackout, the anti-fraud DNS sinkhole, notification suppression and a broader command set that includes shell, SSH and Telnet pivoting, DoS and proxy features.

Technically, a single accessibility grant is enough for full takeover. The RAT logs every app, steals the lock-screen credential, grants itself further permissions, blocks removal through Settings, and survives reboots through the accessibility binding. The sandbox confirmed these behaviors with no traffic reaching the operator. The remote-command capabilities that depend on a live C2 session remain static findings.

For defenders, the priority is early detection of the dropper's VPN pattern and the C2 URI, removal over ADB or in safe mode rather than from the on-device UI, and immediate rotation of the device unlock code and banking credentials. The forensic artifacts documented here, from plaintext preferences to residual settings, support reconstructing the infection timeline even after removal.

---

> Originally published on DarkAtlas: [BTMOB v4.6: Inside a Three-Stage Android Banking RAT](https://darkatlas.io/blog/btmob-v4-6-android-banking-rat)
