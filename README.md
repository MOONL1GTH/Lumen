<div align="center">

<img src="docs/icon.png" width="96" alt="Lumen icon">

# Lumen

**A small, dark, minimal photo and video viewer for Windows, with basic editing.**

Windows 10 and 11

<img src="docs/viewer.png" width="800" alt="Lumen showing a photo">

</div>

## What it does

Open a photo or a video and that's all you see: your file, two arrows, and a few buttons in the corner. Editing tools stay out of the way until you press the pencil.

- **Photos and videos in one app.** Move through everything in a folder with the arrow keys.
- **Real full screen.** The picture covers the whole display. Press `Z` to see it uncropped.
- **Distraction-free video.** Controls hide on their own, with 10-second skip buttons when you need them.
- **Simple editing.** Rotate, crop, adjust brightness, contrast, saturation and warmth, and cut videos into blocks.
- **Updates itself** and speaks English, Spanish, Portuguese, Russian and Chinese.
- **Your originals are safe.** **Save** creates a new file in `Pictures\Lumen` or `Videos\Lumen`.

## Screenshots

| Editing | Video player |
|---|---|
| <img src="docs/editing.png" alt="Editing tools"> | <img src="docs/video.png" alt="Video timeline"> |

| Installer | Uninstaller |
|---|---|
| <img src="docs/installer.png" alt="Installer"> | <img src="docs/uninstaller.png" alt="Uninstaller"> |

## Install

1. Download `Lumen-Setup.exe` from the [Releases](../../releases) page.
2. Run it. The installer isn't code-signed, so if SmartScreen appears, choose **More info → Run anyway**.
3. Pick a language (English, Español, Português, Русский, 中文), a folder and your options.

No admin rights needed. It installs to `%LOCALAPPDATA%\Programs\Lumen` by default, and FFmpeg is included.

To make Lumen your default viewer, confirm it in the Windows Settings page the installer opens.

To uninstall, go to **Settings → Apps → Installed apps → Lumen**. Your saved files are kept unless you tick the boxes to delete them.

## Supported formats

| Type | Formats |
|---|---|
| Photos | JPG, PNG, BMP, GIF, TIFF, WebP, HEIC/HEIF, ICO, AVIF, JXL, TGA, PSD, DDS, EXR, HDR, PPM, QOI, JP2 |
| Videos | MP4, MKV, MOV, AVI, WebM, WMV, FLV, M4V, MPG, MPEG, TS, M2TS, MTS, 3GP, OGV, VOB, MXF, ASF |

HEIC and some other photo formats depend on the image codecs installed in Windows.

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
| Set trim start / end (edit mode) | `[` / `]` |
| Undo all edits | `Ctrl+Z` |
| Split video at the playhead (edit mode) | `S` |
| Remove or restore a block (edit mode) | `X` or `Delete` |
| Save / open | `Ctrl+S` / `Ctrl+O` |
| File info | `I` |

## Updates and settings

Lumen checks for new versions when it opens. Open **Settings** (top right) to update, go back to another version, change language or decoding, or uninstall.

## Good to know

- Camera data is kept when saving JPEG to JPEG. HEIC, ICO, PSD, DDS and HDR photos save as PNG; animated GIFs use the first frame.
- Edited videos are re-encoded. AVI, WMV and other older containers save as MKV.
- Playback uses the first audio track. Picture-based subtitles can't be saved into MP4, and Dolby Vision isn't preserved.

## Credits

Video playback and export use [FFmpeg](https://ffmpeg.org). FFmpeg is a separate program, licensed under the GPL v3.
