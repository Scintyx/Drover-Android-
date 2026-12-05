# Drover Android 1.0.0 — release validation build

Replace `Drover-Android-Source.zip` in your existing GitHub repository; the usual debug build workflow is unchanged. Version code 13. Retain v0.9.2 as the tested fallback. No APK is bundled.

- About Drover under Appearance & updates displays the version and offline privacy/third-party notices. All 18 language selections retained; each of the 16 expanded locales now covers 90 common strings, up from 70. Long notices and some technical text remain English. Translations are draft pending review.
- DirectMode, LocalSocks, VPN service (including the disconnect fix), UsageLedger, IdlePolicy, manifest and native dependency fetch script are unchanged. No additional background timers, probes or permissions. Battery consumption is not measured here.
- Optional `extras/validate-zip-build.yml` builds and checks lint, native alignment and signatures. Optional `extras/signed-zip-build.yml` now names the 1.0.0 APK/tag correctly. It still requires your own key and only creates a draft prerelease if requested. Normal debug workflow needs no edits.
- See RELEASE-CHECKLIST.md, PRIVACY-POLICY.txt, THIRD-PARTY-REVIEW.md, SECURITY-REVIEW.md and RELEASE-SIGNING.md. Native review, full licensing, Android tests and signing remain release gates. Source version 1.0.0 does not mean public-release approval.

---

# v0.9.2 — disconnect lifecycle hotfix

Explicit shutdown now publishes Disconnected after cleanup on the main thread, without waiting for Android to destroy a bound VPN service. Duplicate finalization is guarded, and an old instance cannot close the replacement relay. No additional polling is introduced. No changes to DirectMode, LocalSocks, native dependency or languages. If shutdown itself hangs in native code, this patch does not impose a timeout or falsely report completion; force-stop via Android App info and report the issue. Android lifecycle behavior requires real-device testing.

# Drover Android 0.9.1 — language and signing update

18 language options; see `RELEASE-SIGNING.md` for scope, signing instructions and Play Protect guidance. The 0.9.0 release-candidate notes below are retained for history. This version remains a release candidate pending Android testing, dependency review and signing.

# Drover Android v0.9.0 — release candidate

**Phone ZIP workflow:** replace the existing `Drover-Android-Source.zip` in GitHub. No workflow changes needed for the usual debug APK. Version code 10. Keep v0.8 as a fallback.

- Local SOCKS handshakes now have a 16-pending-connection cap and a 10-second total socket-read deadline. Credentials use a timing-resistant comparison. Legitimate authenticated forwarding continues with its original streams and timeouts.
- The exported launcher no longer automatically connects from an incoming tile action: it requires a user confirmation. Direct Quick Settings connection with prior VPN permission is unchanged.
- Explicitly disable Android cleartext HTTP policy for app components that honor it; this does not restrict raw forwarded sockets or change Discord traffic.
- DirectMode, native dependency, network handoff and idle dashboard policy unchanged.
- Optional `extras/signed-zip-build.yml` now creates a signed artifact and, when selected manually, a draft prerelease with APK and SHA-256. No key is bundled; the ordinary ZIP workflow remains a debug build. A draft requires manual review and publication.
- See `SECURITY-REVIEW.md` for limitations and release gates. No compiled APK or external audit certification is included.

---

# Drover Android v0.8.0 — intelligent operation

**Phone ZIP workflow:** replace the root `Drover-Android-Source.zip` in your existing repository; keep the existing workflow. Version code 9. Keep the working v0.7 APK and ZIP. No APK is included.

## Changes

- Smart idle dashboard: after 15 seconds without a change in forwarded payload totals, the visible compact dashboard refreshes every five seconds instead of two. Activity is recognized at the next refresh. Expanded diagnostics remain at one second, state changes refresh immediately, and no dashboard refresh occurs while disconnected or off-screen. This does not pause the VPN or Discord networking. Native engine, network selection, underlying callback cadence, VPN socket protection and DirectMode.java are unchanged.
- Unused relay worker threads now expire after 15 seconds instead of 30. Active workers are unaffected. UDP sockets retain the existing 30-second DNS and 180-second other timeout windows, but recent successful sends keep an outbound-only flow alive when a receive times out. Flow retirement and send are coordinated; association shutdown is synchronized against flow creation. Native engine may independently time out sessions. No additional sweep timer or network traffic is introduced.
- Existing watchdog also recognizes a closed local SOCKS relay. Recovery remains bounded by the existing two-minute retry limit and monitor cadence; this does not detect every stalled-but-running connection. Active calls may be interrupted during recovery.
- Expanded diagnostics display open tracked relay sockets and current worker count. Appearance & updates includes the latest 40 state transitions (in memory, local timestamps and network types only), plus share/import settings. Event history is lost when the app process stops and is included in shared diagnostics. It does not contain raw errors or destination IPs.
- Settings backup is plain JSON shared through the Android share sheet; paste into Import settings while disconnected. It includes theme, language, direct mode, auto reconnect, notification timer and the configured public release repository. No keys, credentials, VPN consent, traffic history or boot permission are exported. Import validates fields and disables automatic update checks and boot startup; enable these again manually if desired.
- Power button uses system haptic feedback; the launcher uses an adaptive icon. Existing themes and language support are preserved; event descriptions remain English.
- Persistent signing remains optional via the user-owned key and signed ZIP workflow described below. Do not embed or share signing keys. A one-time uninstall is usually needed when transitioning from a different signer.

## Validation

Host Java tests passed for Direct sequence and same-source-port behavior, TCP and UDP forwarding, IPv6 framing, variable packet sizes, traffic accounting, outbound-only activity beyond a receive timeout, idle socket cleanup and recreation, relay shutdown, idle dashboard policy, bounded privacy-safe event history and version comparison. DirectMode.java and scripts/fetch-engine.sh are byte-identical to v0.7. Android SDK/Gradle unavailable here; APK compilation, settings import/export UI, adaptive icon, lifecycle recovery, incoming calls, notification reliability, and measured battery savings require device testing. The idle display policy reduces scheduled visible dashboard refreshes by 60% during sustained idle; actual battery effect is not measured. No added background probes, wake locks or permission requests. Use only where permitted.

---

Historical notes (older versions):

# Drover Android v0.7.0 — battery efficiency and stability

**Phone ZIP workflow:** replace the root `Drover-Android-Source.zip` in your existing GitHub repository. Keep your existing working build workflow. Version code 8; version name 0.7.0. Keep v0.6.0 APK and source as fallback. No compiled APK is in this archive.

## Battery changes

- Android network callbacks replace the normal 3-second service polling loop; callback bursts are coalesced for 750 ms on the existing service executor. A 60-second fallback checks the native engine and underlying network; if callback registration fails the service retains the previous 3-second check. The timer does not acquire a wake lock or wake a sleeping device. No new network probes, keepalives, location access or battery-exemption requests are introduced. Network selection, TCP socket protection, VPN configuration and DirectMode.java remain unchanged. Auto-reconnect may restart a stopped native engine once; repeated stops within two minutes terminate the tunnel rather than spin. This does not detect every stalled-but-running connection.
- Reuse UDP receive and send packet buffers and avoid copies of UDP payloads. DNS-only upstream UDP flows expire after 30 seconds without a response; the existing 180-second timeout remains for other flows. TCP worker model and native dependency are unchanged.
- No dashboard timer while disconnected or off-screen. With the app visible, compact mode refreshes every two seconds, expanded diagnostics every second. Status changes notify the visible activity. Opt-in automatic GitHub checks are limited to once per 24 hours on app launch; manual checks are unchanged.
- No extra periodic timer for history: changed payload counters are checkpointed about every five minutes by the existing monitor and on graceful disconnect. Only changed totals are saved. History is approximate: traffic is attributed to the local date at checkpoint, recent traffic may be missing, abrupt process termination may lose uncheckpointed bytes, and totals start with v0.7. Data is stored locally; rolling periods are today, seven days, and thirty days.

## Usability and diagnostics

- Quick Settings attempts direct connection when prior VPN permission exists. If Android rejects the launch synchronously or consent is needed, it opens the existing activity path.
- Expanded diagnostics report last successful upstream TCP connect duration (not voice latency or ping), native watchdog recovery count, and existing per-tunnel counters. Sharing omits detailed error messages, including destination/source IPs. On-device error detail remains available.
- Appearance & updates includes data usage history and a notification timer toggle. Permanent signing still requires your own key; see previous instructions below.

## Validation and limits

Host-side TCP and UDP relay tests, the original DirectMode sequence, same-port behavior, pass-through, accounting, variable-size UDP frames, IPv6 loopback framing, traffic meter and release comparison pass. `DirectMode.java` and `scripts/fetch-engine.sh` are byte-for-byte identical to v0.6. Android SDK and Gradle are unavailable here, so APK compilation, Android callbacks, watchdog recovery, tile launching, saved history and real power consumption are not tested on a phone. A lower scheduled polling rate is not a measured reduction in battery drain; Discord activity, radio state, device sleep behavior and native engine cost may dominate. Test network switches, a long voice call and screen-off idle against v0.6 under similar conditions. Use only where permitted.

---

Historical notes (older versions):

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

The second command is Linux syntax. Keep the key, passwords and base64 output private; base64 is not encryption. Store them securely and back up the keystore independently. In your private GitHub repository go to Settings → Secrets and variables → Actions, and add these repository secrets: `DROVER_KEYSTORE_BASE64` (base64 output), `DROVER_STORE_PASSWORD`, `DROVER_KEY_ALIAS` (`drover` if using the example), `DROVER_KEY_PASSWORD`. Never paste secrets into a chat or commit them. Copy `extras/signed-zip-build.yml` into the repository at `.github/workflows/signed-build.yml`. Run **Build signed Drover release** manually from Actions. The workflow uses a temporary key file, verifies the APK signature and produces a checksum. It does not upload the key. The v0.9 workflow optionally creates a draft prerelease; it never makes it public automatically. Continue using the same key for all future releases; if the previous signer differs, Android requires a one-time uninstall (settings and VPN permission are lost). Only run signing workflows on trusted source. No signing key is generated or bundled here.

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
