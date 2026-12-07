# CopyPulse Support

## Getting started

Download CopyPulse from the official [GitHub Releases page](https://github.com/suleimani1/CopyPulse/releases).

Install the application, launch it and copy some text to observe the visual confirmation.

## Frequently asked questions

### Why does CopyPulse remain running after I close its window?

CopyPulse is designed to run in the background.

Closing the main window hides it without stopping clipboard monitoring.

To exit completely, press Ctrl + Alt + Q or select Exit CopyPulse from the system tray.

### How do I reopen CopyPulse?

Press Ctrl + Alt + O, double-click its system tray icon or launch CopyPulse from its shortcut.

### Does CopyPulse read my clipboard?

No. CopyPulse listens for clipboard change notifications without reading clipboard contents.

### Why does CopyPulse sometimes pulse when I have not pressed Ctrl + C?

Other applications and Windows features may update the clipboard.

CopyPulse responds to clipboard changes regardless of how they were initiated.

### How do I enable automatic startup?

1. Locate CopyPulse in the Windows system tray.
2. Right-click its icon.
3. Enable Start with Windows.

### Why does Windows display a security warning?

The current CopyPulse installer is unsigned.

Verify that the installer was downloaded from the official repository and compare its SHA-256 checksum with the checksum provided on the release page.

Do not run an installer from an untrusted source.

### How do I uninstall CopyPulse?

1. Open Windows Settings.
2. Navigate to Apps and locate CopyPulse.
3. Select Uninstall.
4. Follow the uninstallation instructions.

If the uninstaller reports that CopyPulse is still running, exit the application from the system tray and try again.

### Does CopyPulse support multiple monitors?

Version 1.0.0 displays visual feedback on the primary monitor only.

## Reporting problems

Before submitting a bug report:

1. Check whether you are using the latest version.
2. Search existing issues.
3. Identify the steps required to reproduce the problem.
4. Record your Windows version and CopyPulse version.

Submit a report through the [GitHub Issues page](https://github.com/suleimani1/CopyPulse/issues).

Do not include sensitive clipboard contents or personal information.

## Feature requests

Suggestions for improving CopyPulse are welcome.

Submit feature requests through the official GitHub repository and explain the problem the proposed feature would solve.