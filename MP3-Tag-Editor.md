**English** · [Español](MP3-Tag-Editor-es)

# MP3 Tag Editor

CyberViewer includes a built-in ID3v1 and ID3v2 tag editor integrated directly into the **Properties** modal for local `.mp3` files.

You can inspect technical file details, edit metadata and song lyrics, replace or export cover art, and analyze loudness or tempo without opening an external tool.

---

## Opening the Tag Editor

Open **Properties** while playing or inspecting a local `.mp3` file:

- Press `P` anywhere in the viewer.
- Click the **Properties** button in the viewer toolbar.
- Right-click the audio canvas and choose **Properties**.
- Click the embedded cover art, track title, or artist/album subtitle directly on the audio canvas.

The tag tabs and cover tools appear automatically for local `.mp3` files, while other image, video, audio, or YouTube items show the standard read-only Properties inspector. You can also copy the file name or full path directly from the **Basic** tab.

---

## Tabs Overview

| Tab | What it shows |
|---|---|
| **Basic** | File metadata (name, path, timestamps, folder position, audio technical details) and cover art preview with cover editing actions. |
| **Lyrics** | Dedicated editor for embedded unsynchronized lyrics (`USLT` frame inside ID3v2). |
| **ID3v1** | Classic 30-character ID3v1 / ID3v1.1 fields (`Title`, `Artist`, `Album`, `Year`, `Comment`, standard `Genre` list, and numeric `Track #`). |
| **ID3v2** | Full Unicode ID3v2 metadata (`Title`, `Artist`, `Album`, `Album Artist`, `Track #`, `Disk #`, `Genre`, `Year`, `Comment`, `URL`, `Copyright`, `Publisher`, `Composer`, `Conductor`, `Encoded By`, `Mood`, `Catalog`, `ISRC`, `User Rating`, `Key`, `Track Gain`, `Album Gain`, `BPM`, and `Part Of Compilation`). |

Tabs that already contain tags on disk display a subtle indicator dot. Inside **ID3v2**, click **Unknown fields...** to view and optionally mark extra non-standard frames for deletion.

![Properties modal with the ID3v2 tag editor open and sample metadata](images/wiki-mp3-tag-editor-en.png)

*Properties modal with the ID3v2 tab open and populated tags.*

---

## Editing Cover Art

In the **Basic** tab, hover over or use the cover action bar under the preview to manage embedded artwork:

- **Change cover**: Open a file picker to choose a local JPG, PNG, WebP, GIF, or BMP image as the new embedded cover.
- **Drag and drop**: Drop an image file directly onto the cover preview area inside the Properties modal.
- **Paste cover**: Click **Paste cover** or press `Ctrl+V` (while no text field has focus) to use an image from the clipboard.
- **Save cover as...**: Export a copy of the currently embedded cover image to disk.
- **Remove cover**: Clear the embedded cover image from the MP3 tag.

Cover changes update the preview immediately and are written to the `.mp3` file only when you click **Save** (`Ctrl+S`).

---

## Tag Tools and Audio Analysis

Both **ID3v1** and **ID3v2** tabs provide batch helpers at the bottom of the panel and inline analysis buttons in **ID3v2**:

- **Copy to...**: Copy fields between **ID3v1** and **ID3v2** (and vice versa) without retyping, or parse `Track #`, `Artist`, and `Title` with **Fill from filename**.
- **Case**: Normalize text fields using **Sentence case**, **Title Case**, **UPPERCASE**, **lowercase**, or **Trim whitespace**.
- **Remove tag**: Check this option to strip the active ID3v1 or ID3v2 tag completely on save.
- **Calculate Track Gain**: Use the refresh icon next to **Track Gain (dB)** to compute ReplayGain loudness via bundled FFmpeg analysis.
- **Detect BPM**: Use the refresh icon next to **BPM** to estimate the track tempo from its audio stream.

---

## Saving and Data Safety

Saving is explicit and designed to keep your audio stream intact:

- Click **Save** or press `Ctrl+S` to write changes atomically to the MP3 file.
- MPEG audio frames remain untouched, and unrecognized ID3v2 frames are preserved unless you remove them in **Unknown fields...**.
- Closing the modal or pressing `Esc` with pending edits asks for confirmation before discarding changes.
- After saving, the audio canvas refreshes its title, artist/album subtitle, embedded cover art, and Properties details immediately.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `P` | Open **Properties** and the MP3 Tag Editor for the active track. |
| `Ctrl+S` | Save pending tag and cover changes while the editor is open. |
| `Ctrl+V` | Paste an image from the clipboard into **Basic** cover preview (when not typing in a text field). |
| `Left` / `Right` | Switch between **Basic**, **Lyrics**, **ID3v1**, and **ID3v2** when focus is on the tab bar. |
| `Esc` | Close an open overlay (**Unknown fields...**, dropdown list, or tool menu), or prompt before discarding unsaved edits. |
