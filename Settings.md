**English** · [Español](Settings-es)

# Settings

CyberViewer groups its preferences into six settings tabs. Changes are applied and saved automatically while the configuration window is open. Press `Escape` or choose **Close** when you are finished.

Open settings from the gear button in the title bar, or press `Ctrl+,`.

---

## General

| Setting | Description |
|---|---|
| **Language** | Switch the interface between English and Spanish. |
| **Opening monitor** | Use the last monitor or force a specific connected display when opening the app. |
| **Restore previous session** | Recover the previous tabs, views, and pending rotations when CyberViewer starts. See [Viewing](Viewing). |
| **Remember playback state between tabs** | Enabled by default. A playing video, audio track, or YouTube item resumes when you return to its tab; a paused item stays paused. |
| **When dropping files in the viewer** | Choose whether a drop in the viewer center opens new tabs (default) or replaces the current tab. Drops on the tab strip always open at the release position. |

---

## Appearance

### Accent Color

Choose the accent used throughout the interface:

| Color | Hex |
|---|---|
| **Cyan** | `#00d4ff` |
| **Pink** | `#ff2d78` |
| **Green** | `#a8ff3e` |
| **Orange** | `#ffae00` |
| **Violet** | `#b967ff` |
| **Blue** | `#4d8dff` |
| **Red** | `#ff5c6c` |
| **Mint** | `#45e0c0` |

### Transparency Background

Choose how transparent pixels are shown:

| Style | Description |
|---|---|
| **Auto** (default) | Follows the current theme: dark checkerboard for the CyberViewer and Gray themes, light checkerboard for the Light theme. |
| **Checker-dark** | Dark checkerboard behind transparent pixels. |
| **Checker-light** | Light checkerboard behind transparent pixels. |
| **Solid** | Use a solid background without a checkerboard. |

Installations updated from earlier versions keep their saved choice; the theme-following Auto style is only the starting point for new and migrated setups.

### Image Outline

Enable a subtle outline around the image shown in the viewer.

---

## Interface

| Setting | Description |
|---|---|
| **Sidebar** | Show the thumbnail panel when the app starts. |
| **Status bar** | Show image dimensions, file size, zoom, and thumbnail scan status. |
| **Media type icons in tabs** | Identify images, videos, audio, and YouTube in the tab strip and tab switcher. Enabled by default. |
| **Animated GIFs** | Play animated GIFs in the viewer and thumbnail panel. |
| **Show filename in fullscreen** | Display the current filename over the image in fullscreen. |
| **Auto-hide fullscreen filename** | Hide the fullscreen filename after inactivity. |
| **Auto-hide navigation buttons** | Hide the side navigation buttons after inactivity over the viewer. |
| **Auto-hide delay** | Set the inactivity delay from 0.5 to 10 seconds. |
| **Shortcut button** | Show or hide the quick keyboard shortcut guide in the title bar. |
| **Disable tooltips** | Hide interface tooltips. |
| **Double-click action** | Choose fullscreen, toggle zoom, fit to window, original size, or no action. |
| **Navigation zoom** | Reset to the selected Fit or 1:1 view, or keep the current zoom when changing images. |

---

## Slideshow

| Setting | Description |
|---|---|
| **Interval** | Time between images: 2, 3, 5, or 10 seconds. |
| **Loop folder** | Return to the first image after reaching the end. Enabled by default. |
| **Fullscreen on start** | Enter immersive fullscreen when a slideshow begins. Enabled by default. |

See [Slideshow](Slideshow) for playback controls and keyboard shortcuts.

---

## System

| Setting | Description |
|---|---|
| **Close to tray** | Keep CyberViewer running in the notification area when the window is closed. |
| **Close image on tray hide** | Unload the current image when hiding to the tray. It remains available through Recent images. |
| **Recent images in tray** | Show the recent image list in the tray menu. The list can also be cleared here. |
| **CyberGems Suggestions** | Show other CyberGems suite apps in the tray menu and in the About dialog. |
| **Auto-start** | Launch CyberViewer with Windows, minimized. |
| **Context menu** | Add CyberViewer to the Windows Explorer context menu for supported images. |
| **Multiple Instances** | Allow more than one CyberViewer window. Applies after the next launch. |
| **Toggle hotkey** | Set the global shortcut used to show or hide CyberViewer. The default is `Alt+Shift+V`. |

The context menu integration is managed per user. Multiple-instance windows opened directly with a file are independent from the resident tray launch.

The **Toggle hotkey** row includes two icon buttons: the eraser clears the shortcut (no global hotkey), and the rotate arrow restores the default `Alt+Shift+V`. Both save immediately.

### File Associations

The **File associations** panel shows the current viewer for every supported image, video, and audio format, read live from the Windows registry. Formats where CyberViewer is the default viewer are highlighted; the panel is read-only — Windows manages the actual choice — and the buttons below it open the Windows default-apps settings or refresh the status. The installer offers independent default-viewer checkboxes for images, videos, and audio.

The first time you close the window while **Close to tray** is disabled, CyberViewer asks what to do: **Minimize to tray** keeps the app in the background so images open faster, and **Quit** closes it completely. Marking **Remember my choice** saves the answer so future closes follow it without asking; otherwise the question appears again on the next close.

---

## Backup & Data

### Export and Import

The **Export** action saves a JSON backup containing supported application settings and favorites. The **Import** action reads a compatible JSON backup and restores those values.

Backup files are validated before they are applied. Favorites are sanitized and duplicate paths are removed.

### Scheduled Backups

The **Automatic Backup** section saves settings and favorites on a schedule, enabled by default:

| Setting | Description |
|---|---|
| **Scheduled backups** | Turn scheduled backups on or off. |
| **Frequency** | Create a backup on every startup, hourly, daily, weekly, or monthly. Daily is the default. |
| **Backups to keep** | Keep up to 50 backups; the oldest files beyond the limit are deleted. Five are kept by default. |
| **Location** | Use the default app data folder or pick a custom folder. |
| **Backup Now** | Create a backup immediately. |

The **Available backups** list shows each file with its timestamp, and offers **Restore** and **Delete**. Restoring replaces current preferences and favorites with the chosen backup; a safety backup of the current state is saved automatically before restoring.

### Data and Diagnostics

| Action | Result |
|---|---|
| **Open data folder** | Open the local folder where CyberViewer stores settings and thumbnail cache. |
| **Clear thumbnail cache** | Remove generated thumbnails. They are recreated as needed. |
| **Clear recent history** | Clear recent files and folders without changing favorites or real files. |

### Restore Factory Settings

**Restore** resets application preferences to their default values. Favorites and recent files are kept. Confirm the action in the dialog before continuing.

---

## Updates

The update preference is located in the **About** panel rather than Settings. **Check for updates on startup** controls whether CyberViewer checks for a new version when it launches. You can also start a check manually from **Help > Check for updates**.
