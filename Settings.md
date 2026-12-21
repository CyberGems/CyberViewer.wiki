**English** · [Español](Settings-es)

# Settings

CyberViewer groups its preferences into six settings tabs. Changes are applied and saved automatically while the configuration window is open. Press `Escape` or choose **Close** when you are finished.

Open settings from the gear button in the title bar, or press `Ctrl+,`.

---

## Searching settings

The search field sits at the top of the settings sidebar and filters every tab at once while keeping the matching controls editable. Results are grouped under the tab and section they belong to, and a live count shows how many settings matched.

![Settings search filtering every tab with results grouped by tab and section](images/wiki-settings-search-en.png)

*Search across every tab from the pinned sidebar field; matching controls stay editable and results keep their tab and section headings.*

- Type to filter in place; matching labels, descriptions, section names, tab names and option labels are searched, never current values, paths or saved data.
- `Ctrl+F` focuses and selects the search field while Settings is open.
- `Escape` clears a non-empty query first; with an empty query it closes Settings as usual.
- The clear button or clearing the field restores the previous tab and scroll position.

---

## General

| Setting | Description |
|---|---|
| **Language** | Choose English, Spanish, German, French, Italian or Portuguese for the interface, or Automatic to follow the Windows language. English is used when the system language is not shipped. |
| **Target Monitor** | Use the last monitor or force a specific connected display when opening the app. |
| **Restore previous session** | Recover the previous tabs (including a welcome tab), views, and pending rotations when CyberViewer starts. See [Viewing](Viewing). |
| **Remember playback state between tabs** | Enabled by default. A playing video, audio track, or YouTube item resumes when you return to its tab; a paused item stays paused. With this option off, returning to a tab always leaves the media paused. |
| **When dropping files in the viewer** | Choose whether a drop in the viewer center opens new tabs (default) or replaces the current tab. Drops on the tab strip always open at the release position. |

---

## Appearance

### Theme

| Theme | Description |
|---|---|
| **CyberViewer** | Dark interface with an accent color (default) |
| **Gray** | Refined grayscale that keeps the selected accent tint; Silver gives it a monochrome look |
| **Light** | Light interface with an accent color |

![Appearance settings with the Light theme and the Cyan accent](images/wiki-settings-light-en.png)

*Light theme with the Cyan accent in Settings > Appearance.*

### Accent Color

Choose the accent used throughout the interface. Each swatch shows its name in a tooltip, and older Orange, Mint and previous Pink and Red selections resolve to the current choices:

| Color | Hex |
|---|---|
| **Cyan** | `#00d4ff` |
| **Blue** | `#4d8dff` |
| **Violet** | `#b967ff` |
| **Pink** | `#e467a6` |
| **Rose** | `#ffadbb` |
| **Red** | `#ff5757` |
| **Coral** | `#d67c5c` |
| **Amber** | `#ffae00` |
| **Green** | `#a8ff3e` |
| **Silver** | `#c9c9c9` |

![Appearance settings with the Gray theme and the Silver accent](images/wiki-appearance-gray-silver-en.png)

*Gray theme with the Silver accent in Settings > Appearance.*

### Transparency Background

Choose how transparent pixels are shown:

| Style | Description |
|---|---|
| **Auto (follows theme)** (default) | Follows the current theme: dark checkerboard for the CyberViewer and Gray themes, light checkerboard for the Light theme. |
| **Dark grid** | Dark checkerboard behind transparent pixels. |
| **Light grid** | Light checkerboard behind transparent pixels. |
| **No grid** | Use a solid background without a checkerboard. |

Installations updated from earlier versions keep their saved choice; the theme-following Auto style is only the starting point for new and migrated setups.

### Image Outline

Enable a subtle outline around the image shown in the viewer.

### Modal Backdrop Opacity

Adjust the dimming behind dialogs from 40% to 95%; 84% is the default. Settings, About, and video-confirmation backdrops remain proportionally lighter. The choice applies to all three themes.

---

## Interface

| Setting | Description |
|---|---|
| **Sidebar** | Show the thumbnail panel when the app starts. Off by default. |
| **Remember the sidebar state per tab** | Enabled by default. Each tab remembers whether the panel is open or closed, avoiding unwanted folder scans. |
| **Folder sort order** | Order the files of a folder by name, date modified, date created, size, or type. The select at the bottom of the sidebar switches it on the fly. |
| **Descending order** | Reverse the folder order: Z to A, newest first, or largest file first. |
| **Compact Sidebar Cards** | Hide name strips so more files fit; hovering reveals the full name. |
| **Recent Panel on Home** | Show the collapsible recent files and closed tabs list beside the welcome card. On by default. |
| **Status Bar** | Show image dimensions, file size, zoom, and thumbnail scan status. On by default. |
| **Type icons in tabs** | Identify images, videos, audio, and YouTube in the tab strip and tab switcher. Enabled by default. |
| **Open new tabs next to the current tab** | Place a new tab beside the active one. Enabled by default. |
| **Cancel unconfirmed edits when switching tabs** | Discard a pending crop, resize or rotation when you leave the tab. Enabled by default. |
| **Animated GIFs** | Play animated GIFs in the viewer and thumbnail panel. |
| **Save Rotations Automatically** | Save each 90° turn immediately instead of showing pending Save and Discard controls. Off by default. The PNG export may drop metadata, animation, HDR data, and advanced color profiles; see [Editing](Editing#image-quality-and-metadata). |
| **Show Filename in Fullscreen** | Display the current filename over the image in fullscreen. |
| **Auto-hide Fullscreen Filename** | Hide the fullscreen filename after inactivity. |
| **Auto-hide Nav Buttons** | Hide the side navigation buttons after inactivity over the viewer. |
| **Auto-hide Delay** | Set the inactivity delay from 0.5 to 10 seconds (2 seconds by default). |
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
| **Unload Images on Tray Hide** | Unload the current image when hiding to the tray. It remains available through Recent images. |
| **Recent images in tray** | Show the recent image list in the tray menu. The list can also be cleared here. |
| **CyberGems Suggestions** | Show other CyberGems suite apps in the tray menu and in the About dialog. |
| **Auto-start** | Launch CyberViewer with Windows, minimized. |
| **Context menu** | Add CyberViewer to the Windows Explorer context menu for supported images. |
| **Multiple Instances** | Allow more than one CyberViewer window. Applies after the next launch. |
| **Toggle hotkey** | Set the global shortcut used to show or hide CyberViewer. The default is `Alt+Shift+V`. |

The context menu integration is managed per user. Multiple-instance windows opened directly with a file are independent from the resident tray launch.

The **Toggle hotkey** row includes two icon buttons: the eraser clears the shortcut (no global hotkey), and the rotate arrow restores the default `Alt+Shift+V`. Both save immediately.

### File Associations

The **File associations** panel shows the current viewer for every supported image, video, and audio format, read live from the Windows registry. Formats where CyberViewer is the default viewer are highlighted.

- The panel is read-only; Windows manages the actual choice.
- The buttons below it open the Windows default-apps settings or refresh the status.
- The installer offers independent default-viewer checkboxes for images, videos, and audio.

The first time you close the window while **Close to tray** is disabled, CyberViewer asks what to do: **Minimize to tray** keeps the app in the background so images open faster, and **Quit** closes it completely. Marking **Remember my choice** saves the answer so future closes follow it without asking; otherwise the question appears again on the next close.

---

## Backup & Data

### Export and Import

Manual export and import, and the scheduled backups, are documented in [Backup](Backup).

### Data and Diagnostics

| Action | Result |
|---|---|
| **Open data folder** | Open the local folder where CyberViewer stores settings, the thumbnail cache and the Recent preview cache. |
| **Clear thumbnail cache** | Remove generated thumbnails, including Recent previews. They are recreated as needed. |
| **Clear recent history** | Clear recent files, links and folders without changing favorites or real files. |

### Restore Factory Settings

**Restore** resets application preferences to their default values. Favorites and the recent list are kept. Confirm the action in the dialog before continuing.

---

## Updates

**Update notifications** lives on the System tab. It controls whether CyberViewer checks for a new version at launch and shows the update notice on its own.

When an update is available, a button appears in the title bar and opens the update card. The card lists the release notes for your language and offers **Update now**, **Download in background**, **Skip version** and **Later**, depending on the stage.

A manual check from **Help > Check for updates** or **About > Check for Updates** always reports its result, even with notifications off.
