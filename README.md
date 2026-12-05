# Drover Android v0.6.0 — usability and release tools

**Phone ZIP workflow:** replace the root `Drover-Android-Source.zip` in your existing GitHub repository. Do not change the already working workflow for a regular debug APK. Version code 7, version name 0.6.0. Keep the 0.5.1 APK and ZIP as a fallback. No compiled APK is in this archive.

## Features

- Live upload/download speed and total session payload bytes (TCP + UDP). Bytes exclude protocol framing, injected packets, retransmissions and radio overhead; not equivalent to a carrier usage meter. Totals are in memory and accumulate across tunnel handoffs, then reset on a new connection. The last few in-flight bytes at a shutdown may not be counted. Diagnostics other than these totals remain per tunnel.
- Appearance & updates: Dark (default), Light and AMOLED palettes; English (default) and Arabic main activity labels with RTL layout. Technical exceptions, exported reports, Android permission dialogs and service notifications/tile labels may remain English. Appearance changes recreate only the activity, not the VPN service.
- Expand diagnostics and tap Share diagnostics to share a text snapshot via Android's share sheet. A confirmation warns that error messages can include IP addresses. No packet contents, credentials or device identifiers are exported. No automatic diagnostic uploads.
- Optional GitHub release checker: enter your **public Android release repository** as `owner/repo`. It does not use the upstream Windows repository by default. Publish a normal GitHub Release tagged `v0.6.1` (or later) with the APK as an asset. Check manually or enable checks on a fresh app launch. Checks are OFF by default; no background scheduler or automatic installation. The app reads release metadata from api.github.com and opens the configured GitHub Releases page if a newer stable numeric version exists. Private repositories and Actions-only artifacts cannot be checked without further setup; the app does not request or store GitHub credentials. If your repository is private, keep using Actions manually.
- Traffic rates reuse the existing foreground UI timer; no new continuous background polling. No changes to the established network selection, packet decision logic, TCP socket setup, or native dependency. Only payload counters and their accumulation at handoff were added to the forwarding/service code. Actual power savings have not been measured; network monitoring is intentionally unchanged.

## Optional permanent signing with your ZIP-upload repository

The default workflow still generates a debug APK. For a persistent release signer use the extra workflow in `extras/signed-zip-build.yml` (not required to build v0.6). Create a private user-owned key once with JDK keytool, e.g. on your own trusted computer:

```sh
keytool -genkeypair -keystore drover-release.jks -alias drover -keyalg RSA -keysize 3072 -validity 10000
base64 -w0 drover-release.jks
```

The second command is Linux syntax. Keep the key, passwords and base64 output private; base64 is not encryption. Store them securely and back up the keystore independently. In your private GitHub repository go to Settings → Secrets and variables → Actions, and add these repository secrets: `DROVER_KEYSTORE_BASE64` (base64 output), `DROVER_STORE_PASSWORD`, `DROVER_KEY_ALIAS` (`drover` if using the example), `DROVER_KEY_PASSWORD`. Never paste secrets into a chat or commit them. Copy `extras/signed-zip-build.yml` into the repository at `.github/workflows/signed-build.yml`. Run **Build signed Drover release** manually from Actions. The workflow uses a temporary key file, verifies the APK signature and produces a checksum. It does not upload the key or publish a release. Continue using the same key for all future releases; if the previous signer differs, Android requires a one-time uninstall (settings and VPN permission are lost). Only run signing workflows on trusted source. No signing key is generated or bundled here.

## Validation

Host Java tests cover existing forwarding behavior, UDP byte accounting, traffic-rate calculations and update version comparison. Android SDK/Gradle are unavailable in the authoring environment; the APK, theme rendering, RTL layout, activity recreation, handoff accounting, release lookup, and signing workflow need on-device/CI testing. Use only where permitted.

# v0.5.1 — power icon compatibility fix

Replaces the font-dependent power character with a native Android vector drawable, tinted to match the connection state. No networking, service or settings changes. Existing ZIP build workflow is unchanged.

# v0.5.0 — usability update

The v0.4 forwarding classes and pinned native engine are unchanged. This update adds a circular connect/disconnect button with a short state-change animation, an expandable diagnostics panel (collapsed by default), and a monotonic session uptime that starts at the first successful tunnel establishment and continues through network handoffs and temporary network loss. It is session duration, not uninterrupted internet uptime. The notification displays the underlying network and session timer and retains Disconnect. Android system bar/cutout insets are applied to the scroll view. UI refreshes stop while the activity is paused, are slower when disconnected, and do not format the full statistics when diagnostics are hidden. Network monitoring remains at the proven v0.4 interval; no battery benchmarks have been performed.

Start after reboot is OFF by default. Enable it while disconnected, grant VPN permission by connecting once, and unlock the phone after reboot. It starts a VPN only if permission is still granted. Android or manufacturer background-start policies, force-stop, another VPN, or a revoked permission may prevent startup. Open Drover manually in that case. It is not always-on or lockdown VPN support. Disconnect stops the current session; disable the reboot switch if you do not want it to start at the next reboot.

## Existing ZIP workflow

Replace the root `Drover-Android-Source.zip` with this archive. No workflow changes required for a regular debug build. Keep the v0.4 APK and source as a fallback. If Android reports a different signature, uninstall the old debug APK first (this removes app settings and VPN consent). The GitHub runner's debug key may change between builds.

## Optional persistent signing (advanced)

No signing key is included or generated automatically. For a stable signer, create your own keystore once using JDK keytool (keep the keystore and passwords private, backed up securely, and outside the repository):

```sh
keytool -genkeypair -keystore drover-release.jks -alias drover -keyalg RSA -keysize 3072 -validity 10000
```

The Gradle configuration supports a user-owned key via `DROVER_KEYSTORE` (absolute path), `DROVER_STORE_PASSWORD`, `DROVER_KEY_ALIAS`, `DROVER_KEY_PASSWORD`. Set all four securely in the build environment. They apply to both `assembleDebug` and `assembleRelease`; the former is still a debuggable APK. For release, run `gradle --no-daemon :app:assembleRelease` and use `app/build/outputs/apk/release/`. Do not commit keys or passwords to GitHub. On CI use encrypted repository secrets and a temporary key file removed after the build; never publish the key as an artifact. Continue signing all future versions with the same key. Switching from the old runner-generated debug key to a new key requires a one-time uninstall unless the original signing key is available. The existing phone ZIP workflow still produces a debug build and does not automatically configure secrets.

## Validation

Host-side TCP, UDP, direct-packet and pass-through tests were run on this source. Android SDK and Gradle are not available in the authoring environment, so APK compilation, reboot behavior, notification timer, UI insets and battery impact are unverified on-device. No APK is included. The v0.4 network handoff behavior is preserved; only status/notification additions were made to the VPN service. Use only where permitted.

# v0.4.0 — reliability and convenience update

Based on the v0.3 TCP fix and the reported successful Android cellular test. Direct mode is enabled by default and is persisted in private app preferences, as is the optional automatic reconnect setting (also enabled by default). The packet logic and underlying engine version are unchanged. The service checks the underlying network every three seconds and rebuilds the tunnel if the selected network changes; calls may disconnect and traffic may briefly use normal routing during rebuild. This is not a lockdown VPN. With no available network the service waits for a usable network. If the native engine stops unexpectedly or startup fails, it stops rather than retrying indefinitely. Switch off automatic reconnect if the new behavior causes trouble.

Add Drover in Android Quick Settings via Edit tiles. The tile opens the activity to connect (including VPN consent if needed), and disconnects an active or waiting service. The UI reports network type, reconnection count, and TCP port 853 timeouts separately while retaining all errors. No DNS policy has changed. Per-tunnel traffic counters reset when rebuilding. The UI refreshes once per second and avoids rewriting unchanged text. Includes launcher, notification and tile icons. No production signing key, performance benchmarks or compiled APK are included.

For the existing phone-only ZIP upload workflow: replace `Drover-Android-Source.zip` in the same repository, leave your working `.github/workflows/build.yml` unchanged, and download the new APK artifact after the build. The workflow embedded in this archive is for extracted-project repositories only and no longer calls the obsolete SDK setup action.

Host-side forwarding tests pass; the Android lifecycle, tile, network handoff, and settings require real-device validation. Keep the known working v0.3 APK as a fallback. Use only where permitted.

# v0.3.0 TCP socket initialization fix

Android TCP sockets are initialized before VPN protection and network binding. TCP setup failures and remote connect failures are reported separately, with exception messages and nested causes. Error text is selectable and may include IP addresses; no packet contents are recorded. Direct mode behavior is unchanged. This is a targeted fix for the observed 0-success TCP / working DNS failure, not a verified on-device resolution. Use Direct mode OFF first. The existing ZIP-upload workflow remains compatible.

# v0.2.0 diagnostic update

Start with Direct packet mode OFF. Connect and check ordinary Discord messaging before attempting voice. The upstream Wi-Fi or cellular network is selected at connection time; disconnect and reconnect when switching networks. The display now includes TCP connection attempts, byte counters, UDP and DNS packet counts, and the last exception type. No payloads are recorded. This build has not been tested on Android; host-side Java tests cover TCP, UDP and pass-through. The prior build's underlying failure has not been confirmed.

# Drover for Android — 0.1.0 experimental

Independent Android prototype inspired by [Discord Drover](https://github.com/hdrover/discord-drover). No original Delphi code is included. Uses Android VpnService and the MIT-licensed [HevSocks5Tunnel](https://github.com/heiher/hev-socks5-tunnel) 2.19.3 prebuilt Android AAR. The build downloads the pinned artifact and checks its published SHA-256. The project itself does not contain the AAR or an APK.

## Build an installable APK without Android Studio

1. Create a new **private** repository at https://github.com/new (do not initialize it with a README if using git push).
2. Extract this ZIP and push the contents of the `drover-android` folder to the repository, including the hidden `.github/workflows/build.yml` directory. Example commands from that folder:

   ```sh
   git init -b main
   git add .
   git commit -m 'Initial Drover Android prototype'
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
   ```

   Alternatively upload the files in the GitHub web interface, ensuring the workflow file exists at `.github/workflows/build.yml`.
3. Open the repository's **Actions** tab, select **Build Drover APK**, and run the workflow if the push did not trigger it.
4. Once the workflow succeeds, open the run and download the **Drover-Android-APK** artifact. Extract it to find `Drover-0.1.0-debug.apk` and its SHA-256 file. The workflow verifies the APK signature. GitHub artifact download requires sign-in.
5. Transfer the APK to the Android device, allow installation from the chosen file manager if needed, install, then disable that permission again. This is a debug-signed prototype, not a production release.

## Build locally

Requires JDK 17, Android SDK platform 35 and build tools 35.0.0, Gradle 8.9, curl and sha256sum (Linux or WSL). Set `ANDROID_HOME` or configure `local.properties`.

```sh
bash scripts/fetch-engine.sh
bash scripts/test.sh
gradle --no-daemon :app:assembleDebug
```

The APK output is `app/build/outputs/apk/debug/app-debug.apk`. Android Studio can also sync and build the project after the AAR is downloaded. No Gradle wrapper is bundled; the CI explicitly installs Gradle.

## Use

Install official Discord (`com.discord`). Open Drover, tap Connect and grant Android VPN permission. The VPN indicator should appear. Tap Open Discord and try ordinary messaging, then a voice connection. The counters report observed UDP flows and injected flows, not successful calls. Disconnect using the app or notification. Other apps are excluded by the per-app VPN allowlist. Only one VPN can generally operate per profile. Use only where permitted.

## Implementation

- Android 10+ (API 29), target API 35, Java 17, native Hev AAR (four ABIs), native UI with no Compose dependencies.
- IPv4 and IPv6 TUN routes, DNS based on active network with Cloudflare fallback when no usable DNS is reported; protected upstream sockets.
- Authenticated loopback-only SOCKS5 listener with randomly generated credentials; TCP CONNECT and UDP ASSOCIATE; UDP source pinned per association and protected connected socket per destination. No remote proxy or account required. No traffic payload logging or analytics.
- First UDP packet per upstream flow: if payload length is 74 bytes and destination is not DNS port 53, send 00 then 01 from the same socket, wait 50 ms, forward original. All other UDP payloads pass unchanged. Unlike the Windows code's socket tracking, this implementation uses SOCKS association + destination as flow identity. Optional custom packet and external proxy modes are not implemented.
- Bounded worker pool and session counts; foreground notification, VPN consent and revoke handling. Network handoffs may require reconnecting. No always-on/lockdown support.

## Verification and limitations

`bash scripts/test.sh` compiles the pure Java forwarding classes and runs local loopback tests for trigger behavior, source port preservation, SOCKS authentication, TCP relay, UDP relay and stats. These tests do not exercise Android or the native AAR.

The authoring environment lacked Android SDK/Gradle and network access. The APK could not be compiled, signed or installed here. The Android build workflow, Android service lifecycle, native TUN integration, IPv6/DNS, current Android Discord packet format, and ISP compatibility remain unverified. This is a development prototype, not a confirmed functioning bypass. Use a test device and be prepared to stop the VPN if Discord networking fails. The implementation uses a 74-byte heuristic and may affect unrelated Discord UDP flows of that length. The loopback relay's UDP peer is fixed after the first valid packet; it is not a general-purpose public proxy.
