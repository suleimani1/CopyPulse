# Changelog

All notable public changes to CopyPulse will be documented in this file.

## [1.0.0]

Initial public release.

### Added

- Windows clipboard change detection.
- Visual screen pulse confirmation.
- Support for clipboard changes across different content types.
- Background application operation.
- System tray integration.
- Automatic startup option.
- Global keyboard shortcuts.
- Single-instance protection.
- Activation of the existing application instance when launched again.
- Custom application, tray and installer icons.
- Windows installer and uninstaller.

### Reliability

- Improved screen pulse animation lifecycle.
- Prevented multiple active application instances.
- Added graceful application shutdown during uninstallation.
- Improved installation directory cleanup.
- Added silent background startup.

### Known limitations

- Visual feedback is limited to the primary monitor.
- Pulse appearance is not configurable.
- Installer is unsigned.
- Windows 11 and ARM64 compatibility have not been independently verified.
- Upgrades while the application is running require further validation.