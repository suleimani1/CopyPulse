<div align="center">

<img src="assets/CopyPulse.png" width="120" alt="CopyPulse logo">

# CopyPulse

**Visual confirmation for clipboard changes on Windows.**

A lightweight, privacy-first desktop utility that briefly dims your screen whenever the Windows clipboard changes.

[Download CopyPulse](https://github.com/suleimani1/CopyPulse/releases) · [Report a Bug](https://github.com/suleimani1/CopyPulse/issues/new?template=bug_report.yml) · [Request a Feature](https://github.com/suleimani1/CopyPulse/issues/new?template=feature_request.yml)

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Architecture](https://img.shields.io/badge/architecture-x64-lightgrey)
![Downloads](https://img.shields.io/github/downloads/suleimani1/CopyPulse/total)

</div>

## Why CopyPulse?

Have you ever copied something and immediately wondered whether it was actually copied?

CopyPulse provides subtle visual feedback whenever your clipboard changes, without interrupting your workflow or displaying unnecessary notifications.

## Features

- Brief, subtle screen pulse when the clipboard changes.
- Supports clipboard changes involving text, images, screenshots and other content types.
- Runs quietly in the background.
- System tray integration.
- Optional automatic startup with Windows.
- Global keyboard shortcuts.
- Single-instance protection.
- No account or internet connection required for normal operation.
- No reading, storing or transmitting clipboard contents.

## Screenshots

### Main application

![CopyPulse main window](assets/screenshots/main-window.png)

### System tray integration

![CopyPulse system tray](assets/screenshots/system-tray.png)

### Installation

![CopyPulse installer](assets/screenshots/installer.png)

## Download

Download the installer from the [GitHub Releases page](https://github.com/suleimani1/CopyPulse/releases).

## System requirements

| Requirement | Details |
|---|---|
| Operating system | Windows 10 x64, tested on version 22H2 |
| Architecture | x64 |
| .NET installation | Included with the application |
| Administrator privileges | Not normally required |
| Internet connection | Not required for normal operation |

Windows 11 and ARM64 compatibility have not been independently verified.

## Installation

1. Download `CopyPulse-Setup-1.0.0.exe` from GitHub Releases.
2. Run the installer.
3. Follow the installation instructions.
4. Launch CopyPulse.
5. Copy something to observe the screen pulse.

The installer is currently unsigned. Windows may display a SmartScreen warning. Only download CopyPulse from its official repository and verify the installer checksum before installation.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Ctrl + Alt + O | Open CopyPulse |
| Ctrl + Alt + Q | Exit CopyPulse |

Closing the main window keeps CopyPulse running in the background. To stop monitoring completely, use the Exit option in the system tray or the exit keyboard shortcut.

## Privacy

CopyPulse listens for Windows clipboard change notifications without accessing clipboard contents.

It does not collect clipboard data, require an account or include application telemetry.

Read the [Privacy Policy](PRIVACY.md) for more information.

## Current limitations

- Visual feedback is limited to the primary monitor.
- Pulse duration and intensity are not configurable in v1.0.0.
- Clipboard changes initiated by other applications may also trigger the pulse.
- Windows 11 and multi-monitor configurations require further testing.

## Feedback

Your feedback helps improve CopyPulse.

- [Report a bug](https://github.com/suleimani1/CopyPulse/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/suleimani1/CopyPulse/issues/new?template=feature_request.yml)
- [View existing issues](https://github.com/suleimani1/CopyPulse/issues)

Please do not include sensitive clipboard contents or personal information in public reports.

## Additional information

- [Privacy Policy](PRIVACY.md)
- [Software Usage Terms](TERMS.md)
- [Support and Troubleshooting](SUPPORT.md)
- [Changelog](CHANGELOG.md)

## License and distribution

CopyPulse is proprietary software distributed free of charge for this release. Its source code is not publicly available.

Copyright © 2026 CopyPulse. All rights reserved.