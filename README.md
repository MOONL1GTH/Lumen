<div align="center">

<img src="docs/icon.png" width="96" alt="Lumen icon">

# Lumen

**A small, dark, minimal photo and video viewer and editor for Windows.**

Beta · Windows 10 and 11

[Download](../../releases) · [Features](#features) · [Video editor](#video-editor) · [Shortcuts](#shortcuts)

<img src="docs/viewer.png" width="800" alt="Lumen showing a photo">

</div>

## What it does

Open a photo or a video and that's all you see: your file, two arrows and a few buttons in the corner. Editing tools stay out of the way until you press the pencil.

## Home

<div align="center">
<img src="docs/home.png" width="800" alt="Lumen's home screen, with no file open">
</div>

Drop a file onto the window or choose **Open file**. From the top right you can also reach your saved files and Settings. In December, the home screen gets lights, trees and falling snow.

## Video editor

<div align="center">
<img src="docs/editor.png" width="800" alt="Lumen's video editor with its thumbnail timeline">
</div>

1. Open a video and press the pencil to show the timeline with thumbnails.
2. Press `S` to split at the playhead.
3. Drag a block to move it, or drag its edges to trim it.
4. Press `X` to remove a block, or to bring it back.
5. Press **Save**. The result goes to `Videos\Lumen`.

## Features

**Viewing**
- Photos and videos in one app. Move through a folder with the arrow keys.
- Full screen that covers the whole display. Press `Z` to see the picture uncropped.
- Video controls hide on their own, with 10-second skip buttons when you need them.
- Pick a size from `.ico` files, or browse them all.

**Editing**
- Rotate, crop and adjust brightness, contrast, saturation and warmth.
- Split, reorder, trim and remove video blocks.
- Your originals are safe: **Save** creates a new file in `Pictures\Lumen` or `Videos\Lumen`.

**Comfort**
- Updates from inside the app.
- English, Español, Português, Русский and 中文.
- Hardware or software video decoding.

## Screenshots

| Editing a photo | Video player |
|---|---|
| <img src="docs/editing.png" alt="Photo editing tools"> | <img src="docs/video.png" alt="Video playback bar"> |

| Installer | Uninstaller |
|---|---|
| <img src="docs/installer.png" alt="Installer"> | <img src="docs/uninstaller.png" alt="Uninstaller"> |

| Settings |
|---|
| <img src="docs/settings.png" alt="Settings window"> |

## Install

1. Download `Lumen-Setup.exe` from the [Releases](../../releases) page.
2. Run it. The installer isn't code-signed, so if SmartScreen appears, choose **More info → Run anyway**.
3. Pick a language, a folder and your options.

No admin rights needed. It installs to `%LOCALAPPDATA%\Programs\Lumen` by default, and FFmpeg is included.

To make Lumen your default viewer, confirm it in the Windows Settings page the installer opens.

## Updates and settings

Lumen checks for new versions when it opens. You can update now, or choose when to be reminded. In **Settings** you can check for updates, go back to another version, change the language or video decoding, and uninstall.

## Uninstall

Use **Settings → Uninstall Lumen** inside the app, or **Windows Settings → Apps → Installed apps → Lumen**. Your saved files are kept unless you tick the boxes to delete them.

## Supported formats

| Type | Formats |
|---|---|
| Photos | JPG, PNG, BMP, GIF, TIFF, WebP, HEIC/HEIF, ICO, AVIF, JXL, TGA, PSD, DDS, EXR, HDR, PPM, QOI, JP2 |
| Videos | MP4, MKV, MOV, AVI, WebM, WMV, FLV, M4V, MPG, MPEG, TS, M2TS, MTS, 3GP, OGV, VOB, MXF, ASF |

HEIC and some other photo formats may depend on the image codecs installed in Windows.

## Shortcuts

| Action | Key / mouse |
|---|---|
| Previous / next file | `←` `→` |
| Zoom | Mouse wheel, `+` `-`, double-click on photos |
| Fit / actual size | `0` / `1` |
| Full screen | `F11` or `F` |
| Fill screen / whole picture (full screen) | `Z` |
| Rotate / crop / adjust | `R` / `C` / `E` |
| Play, pause | `Space` |
| One frame back / forward | `,` / `.` |
| Split video (edit mode) | `S` |
| Remove or restore a block (edit mode) | `X` or `Delete` |
| Set start / end of the current block | `[` / `]` |
| Undo all edits | `Ctrl+Z` |
| Save / open | `Ctrl+S` / `Ctrl+O` |
| File info | `I` |

## Good to know

- Camera data is kept when saving JPEG to JPEG. HEIC, ICO, PSD, DDS and HDR photos save as PNG; animated GIFs use the first frame.
- Edited videos are re-encoded. AVI, WMV and other older containers save as MKV.
- Exporting separated or reordered blocks keeps only the first audio track, without subtitles.
- Playback uses the first audio track. Picture-based subtitles can't be saved into MP4, and Dolby Vision isn't preserved.

## Credits

Video playback and export use [FFmpeg](https://ffmpeg.org), a separate program licensed under the GPL v3.
