**English** · [Español](File-Operations-es)

# File Operations

CyberViewer handles common tasks around viewing images and media: opening files and folders, inspecting properties, saving copies, using the clipboard, moving files to the Recycle Bin, printing, exporting PDFs, and opening a file's location.

---

## Opening Images and Folders

Use the **File** menu or the following shortcuts:

| Action | Shortcut | Result |
|---|---|---|
| **Open media** | `Ctrl+O` | Choose one supported image, video, or audio file. |
| **Open folder** | `Alt+O` | Choose a folder and load its images in natural order. |
| **Show in Folder** | `W` | Open the current image's location in Windows Explorer. |
| **Paste image** | `Ctrl+V` | Load an image from the clipboard. |

You can also drag supported files or folders into the viewer. The open dialog remembers the last folder used.

- Center drops open files in new tabs by default or can replace the current tab.
- Dropping on the tab strip opens files at the position where you release them.
- Recently opened images, local media, YouTube links and folders are available under **File > Recent** and **File > Recent folders**. Each list keeps up to 10 entries, and missing paths are removed when they are selected.

See [Viewing](Viewing) for the complete list of supported formats and loading methods.

---

## Saving

### Save a Rotation

Rotation is initially a preview. When a rotation is pending:

- Use the floating **Save** button to write it to the current file.
- Enable **Save copy** beside the pending rotation controls to export a deduplicated `_rotated.png`; the original stays untouched.
- Press `Enter` to save the pending rotation.
- Press `Escape` or use **Discard** to restore the original orientation.

Saving a rotation renders the image at full resolution. If the rotated image came from the clipboard and has no disk path yet, CyberViewer creates a PNG under the default Pictures folder before saving.

With **Settings > Interface > Save Rotations Automatically** enabled, each turn skips the preview controls and uses this same save operation immediately. See [Editing](Editing#image-quality-and-metadata) for the PNG export limits.

### Save As

Use **File > Save As** or `Ctrl+S` to save the current image to a new file. The dialog offers PNG, JPEG, and an all-files option. The default name uses the `_copy` suffix and the original file is preserved.

Crop, resize, and color adjustments also default to saving a new copy. Their options and suffixes are documented in [Editing](Editing).

---

## Clipboard

### Copy Image

Use **File > Copy image**, the toolbar copy button, or `Ctrl+C` to place the current image on the clipboard as PNG data. A pending rotation is included in the copied view.

### Paste Image

Use the top-level **Paste image** command or `Ctrl+V` to load an image from the clipboard. When the clipboard holds no image but a YouTube link, `Ctrl+V` opens the link in the YouTube viewer instead. The pasted image starts a temporary one-image session. It receives a local path when an edit is saved, and it can also be exported or copied like any other loaded image.

### Copy Name and Path

Image, local video, and audio context menus offer **Copy File Name**. Disk-backed image menus use **Copy Image Path**; video and audio menus use **Copy File Path**.

The **Properties** panel is also available for images, local videos, audio tracks, and YouTube videos or playlists. It shows relevant file or media details, a local video frame or YouTube thumbnail when available, and copy actions for the source path or link and a concise summary.

For local `.mp3` files, **Properties** opens the built-in [MP3 Tag Editor](MP3-Tag-Editor) to edit ID3v1/ID3v2 metadata, lyrics, and embedded cover art without leaving the viewer.

---

## Move to the Recycle Bin

Use the **Delete** key, the toolbar trash button, or the image context menu to move the current disk file to the Windows Recycle Bin. CyberViewer shows a confirmation dialog first.

This operation is recoverable through the Recycle Bin. A pasted image has no disk file to move, so deleting it only removes it from the temporary session.

---

## Show in Folder

Use the toolbar **Show** button or press `W` to open Windows Explorer at the current image. The action is available for images that have a disk path.

---

## Print and Export PDF

Choose **File > Print**, **File > Export PDF**, the toolbar printer button, or `Ctrl+P`. CyberViewer opens one shared preview where you can choose the output settings.

### Page Options

| Option | Choices |
|---|---|
| **Page size** | Fit to image, Letter, A4, Legal, or A3. |
| **Orientation** | Portrait or Landscape for named page sizes. |
| **Margins** | Top, bottom, left, and right values in centimeters. |
| **Preview** | One page with the image contained within the selected page area. |

**Fit to image** sizes the page to the image and disables orientation and margins. It does not split the image across multiple pages.

Use **Print** to send the result to the system print dialog. Use **Save PDF** to choose a PDF path and write the file directly.

---

## Set as Windows Wallpaper

From the **File** menu or the image context menu, choose **Set as wallpaper** and select a layout:

| Layout | Behavior |
|---|---|
| **Fill** | Fill the desktop while preserving the image proportions. |
| **Fit** | Show the whole image while preserving the image proportions. |
| **Center** | Keep the image at its native size and center it. |
| **Span** | Use the image across the desktop wallpaper area. |

This feature is available for disk-backed images on Windows. Pasted or dropped images can also be set as the wallpaper directly, without saving them to disk first.

---

## File Associations

The Windows installer can register CyberViewer as a viewer for these image, video, and audio extensions:

| Format | Extensions |
|---|---|
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| GIF | `.gif` |
| WebP | `.webp` |
| BMP | `.bmp` |
| TIFF | `.tiff`, `.tif` |
| Icon | `.ico` |
| AVIF | `.avif` |
| Video | `.mp4`, `.m4v`, `.webm`, `.mov`, `.mkv` |
| Audio | `.mp3`, `.wav`, `.flac`, `.ogg`, `.oga`, `.opus`, `.aac`, `.m4a` |

Windows may still require you to choose CyberViewer in **Settings > Apps > Default apps** when changing the default viewer.

---

## Multiple Instances

By default, CyberViewer uses a single application instance. Opening another image while it is already running forwards the request to the existing window.

Enable **Settings > System > Multiple Instances** to allow more than one CyberViewer window. The change applies after the next launch. Multiple-instance windows opened directly with a file are independent and do not use the resident tray behavior.
