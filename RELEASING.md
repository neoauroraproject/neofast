# Publishing a release

1. Build the installer from the private source (`client/build-installer.ps1`).
2. In Fleet → Releases: sign the release with the owner's release key.
3. Create a GitHub release here with tag `v<version>` and upload:
   - `NeoFast-Setup-<version>-amd64.exe`
   - `update-stable.json` (or `update-beta.json`), made with `client/scripts/make-update-feed.ps1` from the signed manifest and this release's installer URL.
4. The app checks `releases/latest/download/update-stable.json` without login, verifies the signature and offers the update. The website picks up the new version automatically.

Only signed releases are installed by the app; never upload an unsigned feed.
