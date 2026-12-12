# TapDucky Security Audit (read-only)

Date: 2026-12-12
Scope: full repository at `tap-ducky` v2.0.1+11 (Flutter/Kotlin, GPLv3)
Goal: detect hidden/backdoored behavior beyond the documented HID-injection feature set.

## Verdict

No evidence of malicious or backdoored behavior. Every privileged, root, file,
Bluetooth, notification, and network code path maps to a documented feature.

## Verified surfaces

- Permissions/manifest: INTERNET, FOREGROUND_SERVICE(+SPECIAL_USE),
  POST_NOTIFICATIONS, REQUEST_INSTALL_PACKAGES, WAKE_LOCK, Bluetooth,
  notification listener (BIND_NOTIFICATION_LISTENER_SERVICE), secret-code
  receiver. No SMS/contacts/location/camera/clipboard permissions at all.
- Network egress: only `AppUpdates.kt` (api.github.com + github release hosts,
  HTTPS enforced, host allowlist, SHA-256 + APK signing cert check) and
  `github_store_service.dart` (api.github.com payload browser). No hardcoded
  IPs, webhooks, telegram/discord/pastebin/ngrok endpoints.
- Root shell: only configfs/USB gadget setup, `/dev/hidgN` writes, loot storage
  under app-private dirs, and `/data/local/tmp` staging for the FAT16 image.
  Root shell commands are built from fixed templates or sanitized values
  (`shEscape`, name regexes); no payload-controlled command execution.
- DuckyScript engine: POWERSHELL/BASH/etc. are only embedded *string* payload
  languages typed to the target, never executed locally. EXFIL writes to the
  app-private `loot.bin`; keystroke reflection reads `/dev/hidgN`.
- Local LLM: LiteRT-LM runs fully offline on a user-picked `.litertlm` file;
  Google Play AI delivery dependency is explicitly excluded in Gradle.
- Notification listener: only matches local `TDEU`/`TDEB` trigger codes; logs
  up to 120 chars of notification text to the app's own log bus (no exfil).
- Secret-code receiver: validates action + a configured, enabled binding +
  `hiddenExecution` setting; only starts the foreground script service.
- Dependencies: 100 pub.dev hosted + 5 sdk entries, no git/path overrides;
  Gradle repos only google/mavenCentral/gradlePluginPortal; Gradle wrapper
  pinned with SHA-256.
- Assets: `usbids.sql` is a plain usb.ids dump (25k inserts, schema only);
  `assets/db/usbids.sqlite` is gitignored/generated locally. All PNGs have no
  trailing/appended data. No native libs or jars in repo.

## Residual risks (not malicious, worth noting)

- Notification text (120 chars) is written to the in-app log; keep that in
  mind for privacy-sensitive devices.
- Dial-shortcut receiver is exported and defaults `hiddenExecution` to true if
  prefs are unreadable; it still requires an explicitly configured, enabled
  binding, so it cannot run anything by itself.
- `allowBackup` is not disabled, so app prefs/payloads can be included in
  Android auto-backup.
- Local LLM output is user-triggered and only feeds the payload editor draft.

## Cross-check with an audit from Qwen4 35B A3B

Both audits reach CLEAN.

What the Qwen4 audit covered that this one did not:
- Upstream integrity: local tree verified byte-identical to `iodn/tap-ducky`
  master (`adb7fb0`) via GitHub API (re-verified: still `adb7fb0`, 168 commits).
- Full-history domain scan across all 168 commits (hosts are all benign:
  github, pub.dev, flutter.dev, f-droid, gnu, w3, docs sites).
- Donation QR decode with zbarimg: BTC and ETH QR payloads match the addresses
  wired into `settings_screen.dart`.
- Debug/profile manifests (only the standard Flutter INTERNET permission).
- `device_filter.xml` confirmed dead code (no reference, no USB attach filter).
- No keystore/secret material ever committed; update checker defaults OFF.

What this audit covered that Qwen4 did not mention:
- `assets/db_src/usbids.sql` (25,426 inserts, schema only) and
  `tools/build_usbids_db.py` (no exec/network); `usbids.sqlite` is generated.
- PNG trailing-data scan (no appended payloads in any image).
- Gradle wrapper pinned via `distributionSha256Sum`.
- `pubspec.lock`: 100 hosted + 5 sdk sources, no git/path overrides.
- No SMS/contacts/location/camera/clipboard APIs anywhere.
- `allowBackup` is not disabled (see residual risks).

Correction to the Qwen4 doc: it prints the ETH address as `0xCaFc52...`, but code
and QR both use `0xCaCc52...` (a valid EIP-55 checksum). The "match" conclusion
is right; the printed string is a typo. Do not copy addresses from that doc.
Also, "only api.github.com" is slightly incomplete: the store additionally GETs
the API-provided `download_url` (normally `raw.githubusercontent.com`), but only
via read-only GETs.

## Open points

- [x] Kotlin sources reviewed (all 26 files, incl. 3971-line GadgetManager)
- [x] Dart sources reviewed (network, file, channel, update surfaces)
- [x] Manifest, gradle, wrapper, workflows, lockfile
- [x] Assets and DB generator script
- [x] Git history (feature commits only, clean tree)
- [ ] Optional: byte-level diff of a release APK vs. a local reproducible build
      (out of scope for a source audit)
