**English** · [Español](System-Tray-es)

# System Tray

CyberViewer can stay in the notification area so images open faster. Right-clicking the tray icon opens the tray card, an anchored popup in the suite style.

---

## Main Card

| Item | Action |
|---|---|
| **Header** | Opens **About CyberViewer**. |
| **Status row** | Shows whether CyberViewer is on screen or hidden in the tray. |
| **Show / Hide** | Toggles the main viewer window. The hotkey is shown next to it. |
| **Open file...** | Picks images, videos or audio with the open dialog. |
| **Recent Files** | The three latest files, with thumbnails and the full path in a tooltip. |
| **View all (n)** | Opens a flyout with up to ten recent files. |
| **Clear recent list** | Empties the recent list from the menu. |
| **Settings** | Opens CyberViewer settings. |
| **Help** | Opens the help flyout. |
| **More from CyberGems** | Opens the suite flyout. Hidden when **CyberGems Suggestions** is off. |
| **Exit** | Quits CyberViewer completely. |

---

## Help

The tray Help flyout and the title-bar burger menu's Help flyout share the same suite order, labels and destinations.

| Item | Action |
|---|---|
| **Keyboard shortcuts** | Restores the CyberViewer window and opens the shortcut guide. |
| **Online documentation** | Opens the CyberViewer wiki. |
| **FAQ** | Opens the wiki FAQ. |
| **Changelog** | Opens `CHANGELOG.md` on the repository's `main` branch. |
| **Report an issue** | Opens the repository Issues page to report a problem. |
| **Copy diagnostic info** | Copies the app, Electron, Chrome, Node and OS diagnostic snapshot to the clipboard. |
| **Star on GitHub** | Stars the repository when possible, or opens GitHub so you can finish the action. |
| **Official website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **Keep visible in tray...** | Opens the standalone floating tray pin tip above the tray with a shortcut to Windows taskbar-icon settings. |
| **Check for updates...** | Looks for a new release on demand. |
| **About CyberViewer...** | Opens the About dialog. |

The tray-pin tip row (and its surrounding separators) is hidden from the in-app Help flyout when tray-only actions do not apply.

---

## Tray Behaviour

- **Close to tray** keeps CyberViewer running in the notification area when the window is closed.
- **Close image on tray hide** unloads the current image while keeping its path in Recent images.
- **Recent images in tray** controls the recent list in the menu and can clear it.
- The first time you close the window with **Close to tray** disabled, the app asks whether to minimize to the tray or quit, and can remember the answer.
- The tray icon can be managed through Windows notification area settings if it is hidden in the overflow. A standalone floating tip appears once automatically after onboarding and can be reopened anytime from **Help → Keep visible in tray...**.

---

## Related Pages

- [Viewing](Viewing) for the recent images workflow.
- [Settings](Settings) for the tray and system options.
- [File Operations](File-Operations) for multiple instances and file handling.
