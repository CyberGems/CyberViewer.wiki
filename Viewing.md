**English** · [Español](Viewing-es)

# Viewing

CyberViewer opens supported images quickly and keeps folder navigation responsive with a thumbnail sidebar, zoom, pan, and fullscreen modes. Images, local videos, and audio open in media tabs with optional session restore; YouTube videos and playlists play in the official embedded player inside a sandboxed view.

---

## Opening Images

### Methods

| Method | Description |
|---|---|
| **File > Open images, videos or audio** | Select a supported media file. |
| **Drag and drop** | Drop an image or folder onto the viewer. |
| **Ctrl+V** | Paste an image from the clipboard. |
| **Command line** | Launch `CyberViewer.exe "path\to\image.png"`. |
| **Explorer context menu** | Right-click a supported image, then choose the preview entry to open it in CyberViewer. |

### Welcome Screen

With no files open, or in a tab opened with **+** or `Ctrl+T`, the viewer shows the welcome screen. The tab is labeled **Home** and gathers the main entry points in one place:

![Home tab with the Open, Paste image and YouTube link buttons and the Recent panel with Files and Closed tabs showing file thumbnails](images/wiki-viewing-home-en.png)

*Home tab with the Open, Paste image and YouTube link actions and the Recent panel with Files and Closed tabs showing file thumbnails.*

- The large **drop icon** opens the file dialog, and hovering or focusing it reveals a flyout with the supported formats grouped into image, video, and audio badges.
- **Paste image** (`Ctrl+V`) loads an image from the clipboard. When the clipboard holds a YouTube link and no image, the button relabels to **Paste YouTube link** and opens the link in the YouTube viewer.
- **YouTube link** (`Ctrl+L`) opens the YouTube link dialog, so a video or playlist can be watched without opening any file. The dedicated button hides while the paste button is in link mode, since both do the same job.
- When recent items exist, a collapsible **Recent** panel appears beside the welcome card, listing local images and media plus YouTube videos and playlists after successful playback. Each row shows a thumbnail when available, and playlist entries use the playlist title resolved from YouTube. Select an entry to reopen it, or collapse the panel to recenter the card. The panel switches between **Files** and **Closed**: the second list shows recently closed tabs and reopens the selected one, and each list has its own clear action with an inline confirmation. The whole panel can be hidden from Settings.
- Recent previews have their own cache folder: it is pruned as entries leave the list, cleaned on startup, and included when clearing the thumbnail cache.
- The sidebar stays closed and its toggle stays hidden on this screen because there are no files to list yet.

### Unavailable Files

When a file cannot be shown, a full-canvas error banner replaces the image. It appears when the file is corrupted, not a real image, or uses an unsupported container, when a restored tab's file no longer exists on disk, or when an audio or video codec is unsupported or the file is damaged.

The banner shows the file name and the reason it failed, with two actions:

- **Locate file** reconnects a tab whose file was moved or renamed by pointing at its new location (shown when the file is missing).
- **Open another file** opens the file dialog to load something else.

While the banner is up, the action bar, status bar, sidebar, and navigation arrows hide, and pan, zoom, and double-click have no effect because there is no image to act on.

- The menus and keyboard shortcuts keep working, so Open, Properties, Move to Trash, and Show in Folder remain reachable.
- Everything returns to normal once the tab shows a valid file again, including an open sidebar panel.

### Supported Formats

| Format | Extensions |
|---|---|
| **JPEG** | `.jpg`, `.jpeg` |
| **PNG** | `.png` |
| **GIF** | `.gif` |
| **WebP** | `.webp` |
| **BMP** | `.bmp` |
| **TIFF** | `.tiff`, `.tif` |
| **Icon** | `.ico` |
| **AVIF** | `.avif` |

### Custom Streaming Protocol

CyberViewer uses a custom `cvlocal://` protocol:

- Image data is streamed instead of being read as one large buffer.
- Large files can start opening without unnecessarily occupying all available memory.
- A path allowlist restricts access to existing image files and their approved folders.

When an image is opened from disk, CyberViewer displays it first and loads neighboring files for the sidebar afterward.

### External File Changes

CyberViewer checks the active image's size and timestamps when the window regains focus, becomes visible after being restored, or when you activate its tab. It does not poll folders or compare file contents in the background.

- An image without pending edits reloads automatically when its file changes on disk, including its sidebar preview.
- If the image has pending edits, CyberViewer keeps those edits and their Undo/Redo history, and shows a warning instead of replacing them. Save or discard the edits to load the external version.
- Clean duplicate tabs of the same file refresh together. Duplicates with pending edits keep their current pixels.
- A deleted image is marked as missing and reloads if the file reappears.
- A very fast overwrite that preserves both the file size and its timestamps may not be detected.

---

## Folder Browsing

![Main viewer with the thumbnail sidebar, image tabs and status bar](images/wiki-viewing-workspace-en.png)

*Main viewer with the thumbnail sidebar open, three image tabs and the status bar.*

### Thumbnail Sidebar

The thumbnail sidebar provides:

- Lazy loading for large folders.
- Priority loading for the active image.
- A radar-style scan indicator with progress.
- Background scanning that pauses briefly while you interact with the canvas.
- A file name under every preview. The card tooltip shows the full path; a name that does not fit scrolls while hovered, and reduced-motion preferences disable that scrolling.
- **Compact Sidebar Cards**, available in **Settings > Interface** and the thumbnail context menu, hides the name strips so more files fit. Hovering a card reveals its full name.
- **Remember the sidebar state per tab**, enabled by default in **Settings > Interface**, keeps each tab's panel open or closed and avoids unnecessary folder scans.
- **Folder order**, switched on the fly from the select and the direction button at the bottom of the sidebar, orders the folder by name, date modified, date created, size, or file type (extension), in ascending or descending order. The same options live in **Settings > Interface**. The order drives both the sidebar cards and previous/next navigation, and the open file stays selected when you change it.
- Right-clicking a card highlights it with the active accent colour and opens the card's context menu. **Properties** there opens the Properties panel for that card's file without changing the image currently open.
- Sliding open and closed transitions. Tabs whose sidebar is collapsed carry a marker with an explanatory tooltip.
- A Favorites view listing marked images in the panel. Open or close it from the star toggle in the title bar or the Favorites menu; closing it returns to the folder image you were viewing before.

### Navigation

| Action | Description |
|---|---|
| **Arrow keys** | Move to the previous or next image. |
| **Sidebar click** | Jump to any image in the current folder. |
| **Start / End controls** | Jump to the first or last image. |
| **Space** | Move to the next image, or play and pause a slideshow. |

By default, images are sorted naturally, so names such as `image2` and `image10` appear in the expected order. Choosing another folder order reorders the sidebar and the previous/next sequence without reopening the current file.

### Thumbnail Cache

- LRU-style cache limited to 200 MB or 2,000 generated thumbnails.
- Up to three thumbnail jobs run concurrently.
- The active image receives priority over bulk thumbnail generation.
- GIF and AVIF thumbnails use a browser decoder when native thumbnail support is unavailable.
- Clear generated thumbnails from Settings > Backup & Data. They are recreated as needed.

---

## Image Tabs

Multiple images open side by side in tabs:

- Open more images through the file picker, drag and drop, or the thumbnail context menu.
- Repeated files open in independent tabs by default. Enable **Reuse an open tab for the same file** to switch to the existing tab instead.
- New and reopened tabs follow **Settings > Interface > Open new tabs next to the current tab**. Turn that setting off to place them at the end; explicit drop positions always win.
- Reorder tabs, search them by name or path, and reopen closed tabs with `Ctrl+Shift+T`.
- Each tab keeps its own zoom, pan, pending rotation, and in-memory Undo/Redo history.
- Folder navigation stays in the current tab; use the thumbnail context menu or middle-click to open another tab.
- A tab with unsaved changes stays open when navigating to another image.
- Optional media type icons distinguish images, video, audio, and YouTube in the tab strip and switcher. Toggle them in **Settings > Interface**. The Favorites tab always keeps its star icon in both places.
- **Settings > General > Remember playback state between tabs** is enabled by default: a playing media tab resumes when you return, while a paused tab stays paused.
- Center drops open files in new tabs by default; you can change this to replace the current tab. Dropping directly on the tab strip always opens files at the release position.

The tab context menu and switcher footer offer **Close duplicate tabs**, which removes one tab per file group. When the strip overflows, the mouse wheel scrolls it smoothly, the edge arrows remain available, and clipped edges fade softly. Tab tooltips close when a context menu opens.

The tab strip itself is full-featured: the **+** button opens the welcome screen in a new tab (`Ctrl+T`, labeled **Home**) and opening a file from it replaces the placeholder, while the list button (`Ctrl+K`) opens the searchable switcher.
Double-clicking the empty strip opens more files; right-clicking a tab offers Add to Favorites, Copy File Name, Copy File Path, Show in Explorer, close, close-left, close-right and close-duplicates actions, while right-clicking the empty strip offers new-tab, find-tab, reopen-closed-tab and close-all.
Arrow keys, `Home`, `End`, and `Delete` move through the strip when a tab has focus.

Tab shortcuts are listed in [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## Playing Videos

Videos play in the same window with compact overlay controls that hide during playback:

- Click the video to pause or resume, and double-click it for fullscreen.
- Use the previous and next buttons to jump between videos in the folder.
- The side arrows from the image viewer stay on screen in the players and step through the tab's file list exactly like they do over an image. They fade with the rest of the playback controls.
- The speed panel in the **…** menu offers 0.25×–3× with a display, a slider, and presets; cycle it with `>` / `<`.
- Hovering the seek bar shows a timestamp and a frame preview.
- Loop, volume, mute, speed, and autoplay preferences persist between sessions.

Video and audio keyboard shortcuts are listed in [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## Playing Audio

CyberViewer plays MP3, WAV, FLAC, Ogg Vorbis, Opus, AAC, and M4A files without conversion. Unusual codec profiles inside these containers may not be supported.

- The seek bar shows the waveform of the whole track, decoded once from the file, with the played part highlighted and a playhead marking the position. Hovering the bar shows the timestamp at that position.
- Tracks over 160 MB keep the plain bar. The decoded shape is cached per file, so returning to a track redraws it instantly.
- Audio shares the video player controls, keyboard shortcuts, volume, loop, and speed settings. The transport stays visible in windowed mode; only fullscreen auto-hides it.
- Previous and next stay within audio files and replace the current tab by default; use the player menu to open neighboring tracks in new tabs.
- Title, artist, or album tags replace the file name in the caption and show the available details. Embedded cover art appears beside the caption and on sidebar cards, including art found during background scans. Tags are read after playback starts so they do not delay it.
- Click the track title or its cover art to open **Properties** for the playing file, the same inspector `P` opens.
- Choose Spectrum, Oscilloscope, Waveform, Radial, Particles, Aurora, Tunnel, Terrain, Helix, Matrix, Prism, or Effects off. The arrows beside the picker, `V`, and `Shift+V`, step through the styles; the selection is remembered.
- The toolbar **Equalizer** provides ten bands, preamp, limiter, six presets, reusable custom mixes, reset and DSP bypass for local audio and video. YouTube is excluded.
- Prism turns the live waveform into an incoming beam and splits the frequency spectrum into coloured ribbons.
- Waveform scrolls an editor-style envelope of RMS body and peak caps around a centre axis. Visuals react to the track, stop drawing while hidden, and remain static when reduced motion is enabled.

---

## Media Properties

Open **Properties** for images, local videos, audio, or YouTube items to inspect the source and relevant metadata. You can also open it from a sidebar card's context menu to inspect that card's file without switching the open image. Local video previews use a frame from the file, and YouTube previews show the thumbnail when available. Playlist properties include the current position and total count when known. Copy actions are available for the source path or link and a concise summary.

---

## Session Restore

Enable **Settings > General > Restore previous session** to recover the previous session when CyberViewer starts:

- Tab order, the active image, views, pending rotations, and pasted images come back.
- Missing files stay in their tabs and can be located again.
- Session data stays local and separate from settings backups; disabling the option removes the saved session.
- Undo/Redo snapshots are not part of the session and become available again only after a new edit in that tab.

---

## Zoom and Pan

### Zoom Range

- **Minimum:** 5%
- **Maximum:** 2000%
- **1:1 view:** 100% of the displayed image pixels, calibrated for Windows display scaling.

### Zoom Methods

| Method | Action |
|---|---|
| **Mouse wheel** | Zoom in or out around the pointer position. |
| **+ / - keys** | Zoom in or out around the center of the viewer. |
| **Zoom controls** | Use the bottom toolbar buttons or zoom slider. |
| **B / 0** | Fit the image to the viewer. |
| **A** | Show the image at its original 1:1 size. |
| **Double-click** | Run the configured double-click action. |

### Zoom Modes

| Mode | Description |
|---|---|
| **Fit to window** | Scale the image to fit the available viewer area. |
| **Original size** | Display the image at 1:1. |
| **Custom** | Keep a user-selected zoom level while viewing. |

The Navigation Zoom setting controls whether changing images resets to the selected Fit or 1:1 view, or keeps the current zoom.

### Pan

- Click and drag to move an image that is larger than the viewer area.
- Touch devices can use a one-finger drag and two-finger pinch.
- The zoom operation keeps the point under the pointer in place as the image scales.

---

## Fullscreen Mode

### Entering Fullscreen

- Press `Enter` or `G`.
- Press `Ctrl+F`.
- Use the fullscreen button in the toolbar or View menu.
- Set the double-click action to Fullscreen in Settings.
- A slideshow can enter fullscreen automatically when it starts.

### Fullscreen Features

| Feature | Description |
|---|---|
| **Ghost UI** | Controls fade out after inactivity. |
| **Immersive view** | Hides the normal window chrome. |
| **Mouse movement** | Brings the available controls back temporarily. |
| **Filename banner** | Shows the current filename when enabled in Settings. |
| **Escape** | Closes overlays or exits fullscreen when no overlay is active. |

---

## Animated GIFs

### Playback

- GIFs animate in the main viewer when animated playback is enabled.
- The active or hovered GIF thumbnail can animate in the sidebar.
- Disable **Animated GIFs** in Settings to show a static frame instead.
- Use the normal navigation controls to move between GIF files.

### Settings

| Setting | Description |
|---|---|
| **Animated GIFs** | Enable or disable animation in the viewer and sidebar. |
| **Background style** | Choose the transparency background shown behind transparent image pixels. |

---

## Video Playback

Open local videos in lightweight media tabs alongside images:

| Format | Extensions |
|---|---|
| **MP4 / M4V** | `.mp4`, `.m4v` |
| **WebM** | `.webm` |
| **MOV** | `.mov` |
| **Matroska** | `.mkv` |

Support depends on the video and audio codecs inside each file and the computer's decoder capabilities.

- Open videos through the file picker, drag and drop, folder navigation, or tabs.
- Play and pause with `Space`, seek 5 seconds with `Left` / `Right`, and mute with `M`. `Up` / `Down` still navigates between files.
- Compact controls sit over the video and hide during playback after inactivity. The `...` menu provides loop, properties, open, and audio information.
- Videos play automatically on open by default; turn **Autoplay on open** off in the `...` menu for manual playback. The preference is saved.
- Use the fullscreen button or `Ctrl+F` for native fullscreen with the complete frame fitted to the screen. `Escape` returns to the window.
- One active player keeps inactive tabs lightweight. Playback position survives tab changes and, when session restore is enabled, restarts.
- Video thumbnails are static frames. Image editing, image copying, wallpaper, and print or export actions are disabled for videos, and slideshows show images only.
- Unsupported codecs show an error. HEVC and multichannel audio are not universally supported; there is no bundled transcoder or external player dependency.

### Codec compatibility reference

The following combinations are covered by CyberViewer's local playback smoke tests. They show tested samples rather than a complete decoder guarantee for every file with the same extension.

| Media | Container / extension | Combination covered by playback tests |
|---|---|---|
| Video | MP4, M4V, MOV, MKV | H.264/AVC video with AAC-LC audio; tested from MP4 and remuxed into the other containers |
| Video | WebM | VP9 video with Opus audio |
| Audio | MP3 | MPEG-1 Layer III, 128 kb/s |
| Audio | WAV | 16-bit PCM, 44.1 kHz, mono |
| Audio | FLAC | 16-bit FLAC, 16 kHz |
| Audio | OGG, OGA, OPUS | Ogg Vorbis at 16 kHz; Ogg Opus, mono voice encoding |
| Audio | AAC, M4A | AAC-LC in ADTS (`.aac`) and MP4 (`.m4a`) |

Files that use these containers can still differ by codec profile, bitrate, sample rate, channel layout, and available Electron/Windows decoders. HEVC and multichannel audio are not universally supported. CyberViewer does not transcode media.

---

## YouTube Playback

Choose **Open YouTube link** in the main menu or press `Ctrl+L` to paste a video, Shorts, live stream, or public playlist link. Links containing a video and a playlist retain that context; timestamps and playlist indexes are supported.

- The official YouTube player provides playback, volume, captions, quality, and its playlist selector.
- Footer controls add previous and next, playlist repeat, retry, and opening the current video in YouTube. The external action keeps the current playlist and playback position, using the system's YouTube app handler when configured or the default browser otherwise.
- Choose **Open local media...** in the footer or press `Ctrl+O` to use the standard file picker. This opens media you already have locally; CyberViewer does not download YouTube videos or extract their streams.
- Use YouTube's own fullscreen button or CyberViewer's fullscreen (`Ctrl+F`). `Escape` leaves app fullscreen or passes through to YouTube's native fullscreen. CyberViewer does not inject scripts or display overlays over the player.
- Do not drop files onto the YouTube player. Drop local media onto the tab strip to insert it there, or use the file picker.
- **Autoplay on open** in the link dialog shares the saved local-video preference.
- One online player is active at a time; changing tabs or suspending the application releases it. Optional session restore retains the current item and playback position.
- Internet access and permission to embed are required. Private, age-restricted, removed, region-blocked, and embedding-disabled items may be unavailable. Errors offer retry or opening in YouTube.
- Remote content runs in a separate sandbox without access to CyberViewer's file or settings APIs. YouTube controls its stream, recommendations, advertising, and data processing under its [API Services Policies](https://developers.google.com/youtube/terms/developer-policies) and [minimum functionality requirements](https://developers.google.com/youtube/terms/required-minimum-functionality).

---

## Multi-Monitor

### Display Selection

- Use the monitor selector in Settings to choose a display or keep the last-used monitor.
- The selected display is remembered for the next launch.
- Fullscreen and normal window placement are DPI-aware on mixed-scale Windows setups.

### Window Management

- Window bounds are clamped to the selected display's work area.
- DPI-inflated saved sizes are corrected automatically.
- Normal window position and size are remembered per display.
- Hover the title-bar filename to see its full path, even while the window is unfocused.

---

## Recent History

### Recent Items and Folders

CyberViewer keeps up to 10 recent items (local images and media, plus YouTube videos and playlists that played successfully) and 10 recent folder paths:

- Access them from File > Recent or File > Recent folders.
- The system tray can show the same recent image list.
- The welcome screen can show the recent list in its collapsible side panel, with an icon or thumbnail for each entry and the real title for YouTube playlists. The same panel has a **Closed** list for recently closed tabs, both lists clear independently, and the panel can be hidden from Settings.
- Recent previews have their own cache folder, pruned as entries leave the list and cleared with the thumbnail cache.
- Clear recent history, folder history, or tray recents from the relevant menu or Settings.
- Missing files and folders are removed when CyberViewer detects that they are no longer available.

### Favorites

Mark images as favorites for quick access:

- Use `F`, the Favorites menu, a tab context menu, or a thumbnail context menu.
- Use the Favorites menu to add, remove, or view favorites.
- Use the star toggle in the title bar or the Favorites menu to open Favorites view; leaving it returns to the folder image that was active before you entered it.
