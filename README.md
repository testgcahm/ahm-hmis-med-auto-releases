# HMIS Med Auto — Official Windows Release

This repository publishes the **HMIS Med Auto** Windows installer. The stable installer, [`HMIS-Med-Auto-Setup.exe`](HMIS-Med-Auto-Setup.exe), is the only release package offered here. See the [GitHub Pages download page](https://testgcahm.github.io/ahm-hmis-med-auto-releases/) for the current version.

## Install on Windows

1. Download `HMIS-Med-Auto-Setup.exe` from the [release page](https://testgcahm.github.io/ahm-hmis-med-auto-releases/).
2. Run the installer and review/follow its prompts. It installs the native host for the current Windows user; it is not a signed installer.
3. In Chrome, open `chrome://extensions` and enable **Developer mode**.
4. Choose **Load unpacked** and select the HMIS Med Auto extension directory available to you. The extension must be loaded by the user in Chrome; this installer does not silently install or register it. This release repository does not publish the unpacked extension directory, so obtain it from your organization or its approved source.

Windows may display a security warning because the installer is unsigned. Do not disable Windows security or bypass a warning. If you cannot verify or proceed with the installer, stop and contact your organization or the publisher.

## Updates

To update the per-user native host, download the current `HMIS-Med-Auto-Setup.exe` from the [release page](https://testgcahm.github.io/ahm-hmis-med-auto-releases/) and run it yourself, reviewing its prompts. This repository does not distribute Chrome extension update files. Obtain an updated unpacked extension directory from your organization or its approved source, update/select that directory through your organization's instructions, then use **Reload** at `chrome://extensions`.

The native host currently responds only to a ping and starts on demand. It does not transfer extension files or run hidden background startup tasks. The installer is per-user; do not run it with elevated privileges unless your organization specifically requires and verifies that action.

## Release metadata

The current stable version and release date are published in [`version.json`](version.json).

## License

Proprietary Release License. Copyright © 2026 HMIS Med Auto. All rights reserved. See [`LICENSE`](LICENSE) for details.
