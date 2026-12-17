# HMIS Med Auto — Windows Installer

This repository publishes the HMIS Med Auto Windows installer. The GitHub Pages site provides the installer, current version, and updated date.

## Install on Windows

1. Download `HMIS-Med-Auto-Setup.exe` from the [release page](https://testgcahm.github.io/ahm-hmis-med-auto-releases/).
2. Run the installer and review its prompts. It installs the native host for the current Windows user; it is unsigned.
3. In Chrome, open `chrome://extensions` and enable **Developer mode**.
4. Choose **Load unpacked** and select the HMIS Med Auto extension directory available from your organization or its approved source. The extension must be loaded by the user in Chrome; the installer does not silently install or register it. This repository does not publish the unpacked extension directory.

Windows may display a security warning because the installer is unsigned. Do not disable Windows security or bypass a warning. If you cannot verify or proceed with the installer, stop and contact your organization or the publisher.

## Updates and behavior

To update the per-user native host, download and run the current installer yourself, reviewing its prompts. This repository does not distribute Chrome extension update files; obtain an updated unpacked extension directory from your organization or its approved source, follow their instructions, then use **Reload** at `chrome://extensions`.

The native host currently responds only to a ping and starts on demand. It does not transfer extension files or run hidden background startup tasks. The installer is per-user; do not use elevated privileges unless your organization specifically requires and verifies that action.

The current version and updated date are published in [`version.json`](version.json).

## License

Proprietary Release License. Copyright © 2026 HMIS Med Auto. All rights reserved. See [`LICENSE`](LICENSE) for details.
