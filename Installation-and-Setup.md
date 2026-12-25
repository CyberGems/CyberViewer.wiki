**English** · [Español](Installation-and-Setup-es)

# Installation and Setup

This guide covers installing CyberViewer on Windows, running it from source, managing integrations, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 4 GB |
| **Disk space** | ~250 MB |
| **Runtime** | None (Electron bundles all dependencies) |
| **Privileges** | Standard user |

## Installation Methods

### Windows Installer

The installer is the recommended option for regular use:

1. Download the latest `CyberViewer-Setup-<version>.exe` from [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases/latest).
2. Run the installer.
3. Choose the installation directory and follow the setup wizard.
4. On the default viewer page, select the independent image, video, or audio associations you want CyberViewer to register.
5. Finish the installation and launch CyberViewer.

The installer writes per-user associations for the selected media types. You can change the default viewer later under **Windows Settings > Apps > Default apps**.

The installer also creates Start Menu and Desktop shortcuts, and includes both the application and its Electron runtime. Its own screens follow the Windows display language and ship English, Spanish, German, French, Italian and Portuguese, the same six languages as the app.

### Portable Build

1. Download `CyberViewer-Portable-<version>.exe` from [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases/latest).
2. Store it in the folder where you want to keep the portable executable.
3. Run it directly. No installation wizard is required.

The portable build stores its settings, session, backups and thumbnail cache in a `data` folder beside the executable, so the whole setup can travel on a USB stick.

The portable build does not apply the installer's file associations automatically. Use Windows Default apps if you want to associate image, video, or audio types manually.

---

## Windows SmartScreen

Windows may display a SmartScreen warning for a new installer or portable build while reputation is being established. This is expected for an unsigned release.

To continue with a file you trust:

1. Click **More info**.
2. Click **Run anyway**.

Only run a downloaded file after verifying that it came from the official [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases) page.

---

## First run

On the first launch with a new profile, CyberViewer opens the three-step quick setup:

1. **Welcome**: choose the interface language, the appearance theme and the accent color
2. **System**: choose whether closing keeps CyberViewer in the system tray, enable the Windows Explorer context menu option, restore the previous session at startup, and open Windows Default Apps if you want CyberViewer as your default media viewer
3. **Ready**: quick tips for opening a file, browsing a folder, fullscreen and showing or hiding the window

Use **Skip** or the close button to finish early; existing profiles skip the quick setup automatically. To reopen it, use **Settings → General → Quick setup → Show quick setup**.

---

## Building from Source

### Prerequisites

| Tool | Requirement |
|---|---|
| **Windows** | Windows 10 or Windows 11, x64. |
| **Node.js** | Current LTS release. |
| **npm** | Included with Node.js. |

### Development Setup

```powershell
git clone https://github.com/CyberGems/CyberViewer.git
cd CyberViewer
npm install
npm start
```

### Validation

```powershell
npm test
npm run lint
npm run i18n:sync
```

`npm run i18n:sync` regenerates `i18n/ui.json`, `i18n/ui.js`, `i18n/menu.json` and `i18n/tray.js` from `i18n/locales/<code>.json`. Edit the catalogs only.

### Production Builds

```powershell
# Build the NSIS installer and portable executable
npm run build

# Build only the portable executable
npm run build:portable
```

Build artifacts are written to `dist/`:

| Artifact | Description |
|---|---|
| `CyberViewer-Setup-<version>.exe` | NSIS installer. |
| `CyberViewer-Portable-<version>.exe` | Portable Windows executable. |

---

## Auto-Start with Windows

Open **Settings > System > Auto-start** to launch CyberViewer with Windows in a minimized state. The setting uses the current Windows user and can also be managed from **Windows Settings > Apps > Startup**.

---

## Auto-Updates

Installed NSIS builds use the GitHub Releases update channel:

1. CyberViewer checks for a new version at startup when **Update notifications** is enabled in **Settings > System** (it is on by default).
2. You can also choose **Help > Check for updates** or use **About > Check for Updates**.
3. If an update is available, a button appears in the title bar. Open it to read the release notes and choose **Update now**, or **Download in background** to keep working.
4. When the download is ready, choose **Restart to update**.

Starting the install shows the unsaved-changes warning first when rotations or other unsaved image edits are still pending: cancel to keep working, or discard to close and install.

Pathless pasted or dropped images whose data is preserved by session restore do not trigger this quit or update warning; closing their tabs still warns. The download and installation are always user-requested. Portable builds cannot self-update inside the app, so download a new portable executable from Releases instead.

---

## System Tray

See [System Tray](System-Tray) for the tray card, every menu entry and the tray options.

---

## Explorer Context Menu

Open **Settings > System > Context menu** to add a CyberViewer action to the Windows Explorer right-click menu for supported image files. Right-clicking one shows a preview entry with a thumbnail, the app icon and a label in the interface language; choosing it opens the file in CyberViewer. The integration is stored for the current Windows user and can be disabled from the same setting.

![Explorer context menu preview entry with a CyberGems thumbnail](images/wiki-explorer-preview-en.png)

*The CyberViewer preview entry in the Explorer context menu.*

---

## File Associations

The installer can register CyberViewer as a viewer for these extensions:

| Format | Extensions |
|---|---|
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| GIF | `.gif` |
| WebP | `.webp` |
| BMP | `.bmp` |
| TIFF | `.tif`, `.tiff` |
| Icon | `.ico` |
| AVIF | `.avif` |
| Video | `.mp4`, `.m4v`, `.webm`, `.mov`, `.mkv` |
| Audio | `.mp3`, `.wav`, `.flac`, `.ogg`, `.oga`, `.opus`, `.aac`, `.m4a` |

The registration is per user. Windows may require an explicit choice in **Settings > Apps > Default apps** before it changes the default viewer.

---

## Multiple Instances

CyberViewer uses one application instance by default. Open file requests are forwarded to the existing window.

Enable **Settings > System > Multiple Instances** to allow more than one window. The setting takes effect after the next launch. A window launched directly with an image file is independent when multiple instances are enabled.

---

## Uninstallation

### Standard Uninstall

1. Open **Windows Settings > Apps > Installed apps**.
2. Find **CyberViewer**.
3. Choose **Uninstall**.

The uninstaller removes the installed program, its shortcuts, the associations created by the installer, and the auto-start entry.

### User Data

Application settings and thumbnail data are stored separately from the program files, normally under `%APPDATA%\CyberViewer`. Uninstalling does not remove this user data.

To remove it completely, close CyberViewer and delete that folder manually after uninstalling. This also removes saved preferences, favorites, recent history, and the thumbnail cache.
