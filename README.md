# AmalOS

Update host for the AmalOS Android app (com.amalos.app).

- `update.json` — the version manifest the app checks (Settings → App Update).
  An update is offered only when `versionCode` is newer than the installed app.
- APK files are published as GitHub Releases (`v1.5.6-update`, …) and linked
  from `update.json` via their release-asset URLs.
