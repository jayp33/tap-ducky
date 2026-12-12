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

## Open points

- [x] Kotlin sources reviewed (all 26 files, incl. 3971-line GadgetManager)
- [x] Dart sources reviewed (network, file, channel, update surfaces)
- [x] Manifest, gradle, wrapper, workflows, lockfile
- [x] Assets and DB generator script
- [x] Git history (feature commits only, clean tree)
- [ ] Optional: byte-level diff of a release APK vs. a local reproducible build
      (out of scope for a source audit)
