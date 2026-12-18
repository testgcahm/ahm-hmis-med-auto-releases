# HMIS Med Auto — Official Release

The official Windows setup executable is the only release download. It installs the Chrome extension files and native messaging host per user; no administrator access is required. The installer is unsigned, so Windows may show its normal warning. Verify you downloaded it from the official release site.

## Download and install

1. Download [HMIS-Med-Auto-Setup.exe](https://raw.githubusercontent.com/testgcahm/ahm-hmis-med-auto-releases/main/HMIS-Med-Auto-Setup.exe).
2. Run the installer. The default location is `%USERPROFILE%\Downloads\HMIS Med Auto`.
3. Setup opens a new Chrome tab and uses the Chrome interface to enable Developer mode if needed, load the extension directory, and verify the extension card. Existing tabs remain open.
4. If Chrome UI Automation cannot identify a control, setup reports the failed step and offers retry; see `%LOCALAPPDATA%\HMISMedAuto\chrome-install.log` for diagnostics.

## Updates and removal

The extension checks for updates on its configured schedule. It does not update without confirmation: choose **Confirm Update** in the extension, after which the native host downloads the official setup and checks its published SHA-256 before applying the per-user update. The native host currently supports connectivity checks and confirmed updates; it does not transfer files.

The installer can be removed through Windows Installed Apps / Programs and Features. It creates no shortcuts. The per-user setup uses Chrome UI Automation to load the extension from the configured install directory; automation modes require the installed `app.exe` native runtime to respond and are blocked if it is missing.

The ZIP and batch-file releases have been retired. See [version.json](version.json) for release metadata.
