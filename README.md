<p align="center">
  <img src="assets/goldfish.png" alt="Goldfish Note icon" width="128" height="128">
</p>

<h1 align="center">Goldfish Note</h1>

<p align="center">
  <b>Capture, record and mark up your screen.</b><br>
  A Windows app by <a href="https://www.bluewindsolution.com/">Bluewind Solution Co., Ltd.</a>
</p>

<!-- download:start (written by installer\publish-release.ps1, do not edit by hand) -->
<h2 align="center">
  <a href="https://github.com/bluewind-solution/GOLDFISH_NOTE_PROD/releases/download/v1.0.1/GoldfishNote-Setup-1.0.1.exe">&#11015; Download for Windows &mdash; v1.0.1</a>
</h2>

<p align="center">
  <code>GoldfishNote-Setup-1.0.1.exe</code> &middot; 103.5 MB &middot; Windows 10 / 11, 64-bit<br>
  SHA-256: <code>3375cbafbeb6555d42d72c94f6a501f7cb9089127a9587598fdacef4c2ee2d08</code><br>
  <a href="https://github.com/bluewind-solution/GOLDFISH_NOTE_PROD/releases">Release notes and older versions</a>
</p>
<!-- download:end -->

<!-- download-mac:start (written by GoldfishNoteMac/scripts/publish-release.sh, do not edit by hand) -->
<h2 align="center">
  <a href="https://github.com/bluewind-solution/GOLDFISH_NOTE_PROD/releases/download/v1.0.1/GoldfishNote-macOS-1.0.1.dmg">&#11015; Download for macOS &mdash; v1.0.1</a>
</h2>

<p align="center">
  <code>GoldfishNote-macOS-1.0.1.dmg</code> &middot; 2.1 MB &middot; macOS 15 or newer, Intel and Apple silicon<br>
  SHA-256: <code>02ac22e78da8f48223bd1c29be02093ca70fe0847b1f6e7659685248b2f48634</code><br>
  Signed and notarized by Apple.
</p>
<!-- download-mac:end -->

---

Goldfish Note takes screenshots, records screen video with sound, and gives you a note where you can draw, write and arrange pictures. Everything stays on your own PC.

## Download

Click the **Download for Windows** link at the top of this page to get the current installer, `GoldfishNote-Setup-<version>.exe`, right away. Release notes and older versions are on the **[Releases page](https://github.com/bluewind-solution/GOLDFISH_NOTE_PROD/releases)**.

This repository only holds the installer files. It does not contain the source code.

## Requirements

- Windows 10 or Windows 11, 64-bit
- About 400 MB of free disk space
- Nothing else to install: the .NET runtime and the video recorder are included
- A microphone is optional (only for recording your voice)

## Install

1. Download `GoldfishNote-Setup-<version>.exe` from the release page and run it.
2. Choose who can use it:
   - **Just me**: no administrator rights needed. Installs in `%LOCALAPPDATA%\Programs\Goldfish Note`. Updates install quietly.
   - **Everyone who uses this computer**: installs in `Program Files`. Windows asks for administrator permission, also for every update.
3. Tick "Desktop shortcut" if you want one, then finish. A Start menu entry is always created.

To remove it, use Windows Settings, Apps, "Goldfish Note", Uninstall.

## What it does

### Screenshots

- **Full screen**, **Region** (drag a box) or **Window** (click a window).
- Optional delay: none, 3, 5 or 10 seconds.
- Goldfish Note hides itself while you pick, so it is never in the picture. Works across several monitors.
- The picture opens in the editor, ready to mark up, copy or save.

### Screen video

- Record the full screen, a region or a window to an **MP4** file (H.264 video, AAC sound).
- A 3-2-1 countdown starts the recording.
- Choose **system sound**, **microphone**, both, or no sound.
- Stop with the Stop button or with **Ctrl+Shift+R** from anywhere. The small recording bar and the region frame are not recorded.
- Videos are saved in `Videos\GoldfishNote`. The launcher has "Play last video", "Show in folder" and "Videos folder" buttons.

### The editor

Tools (press the letter to switch):

| Key | Tool | Notes |
| --- | --- | --- |
| V | Select | Click to select, drag to move, drag the handles to resize |
| P | Pen | Smooth freehand lines |
| H | Highlighter | See-through marker |
| E | Eraser | Removes marks and bucket color, not pictures |
| F | Fill bucket | Click an area to fill it. Click a line to recolor it |
| L | Line | |
| A | Arrow | |
| R | Rectangle | |
| O | Ellipse | |
| T | Text | Click the note and type. Double-click a text to edit it |

- **8 colors** and a size slider (1 to 24).
- **Text format box**: select a text (or type one) and a small box appears above it with font family, size, bold, italic, underline, strikethrough, alignment and color. New texts start with the font and size you used last, even after you restart the app.
- **Undo and redo** for everything, including fills and format changes.
- **Zoom** with Ctrl + mouse wheel, or the Fit and 100% buttons.
- **Save** as PNG or JPG, or **Copy** the whole note to the clipboard.

### Notes and pictures

- A note is a canvas. Drop picture files on it (PNG, JPG, BMP, GIF, TIFF, WebP), or copy a picture or picture files and press **Ctrl+V**.
- The **Add screenshot** buttons in the editor (region, window, full screen) capture the screen and put the picture on the note you are working on. Do it as many times as you like.
- Every picture can be moved and resized. Corner handles keep the shape.
- Change the **note size** (width and height in pixels, up to 10000 px each side) with the numbers or by dragging the orange grips on the note edge. **Scale all** resizes the note, the pictures and the marks together (5% to 1000%).
- **New blank note** starts with an empty note. Choose its paper first: **Empty**, **Lines** (horizontal) or **Grid** (vertical and horizontal). The lines are very light (`#DDDDDD`), thin, and part of the saved picture.
- **Open image...** opens a picture file in a new note.

### Updates

Goldfish Note looks for a new version a few seconds after it starts, and when you click **Check for updates**. If there is one, an orange bar appears. You click **What's new**, then **Update now**. The setup is downloaded, checked with a SHA-256 code, installed quietly, and the app starts again. Nothing is installed without your click.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+Shift+R | Stop a video recording (works from any program) |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+S | Save as PNG or JPG |
| Ctrl+C | Copy the note as a picture |
| Ctrl+V | Paste a picture or picture files |
| Ctrl+B / I / U | Bold / italic / underline for the selected text |
| Delete | Delete the selected item |
| Esc | Deselect |
| Ctrl + mouse wheel | Zoom |

## Privacy

- No account, no sign-in, no ads.
- Your screenshots, videos and notes are never uploaded. They stay on your PC.
- The only network use is the update check and the update download.

## Where files are

| What | Where |
| --- | --- |
| Videos | `Videos\GoldfishNote` |
| Saved pictures | the folder you choose (the Save window starts in `Pictures\GoldfishNote`) |
| Your last text font and size | `%APPDATA%\GoldfishNote\text-style.json` |

## Third-party software

Goldfish Note includes these programs:

| Name | Used for | License |
| --- | --- | --- |
| [FFmpeg](https://ffmpeg.org/) (a "full" build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) | Recording video | GNU GPL version 3 |
| [NAudio](https://github.com/naudio/NAudio) | Recording sound | MIT |
| .NET runtime | Running the app | MIT |

FFmpeg is separate software with its own license. Its source code and license text are available from [ffmpeg.org](https://ffmpeg.org/download.html) and [gyan.dev](https://www.gyan.dev/ffmpeg/builds/).

## About

Goldfish Note is made by **Bluewind Solution Co., Ltd.**, a software engineering and IT consulting company in Thailand, founded in 2012.
Website: <https://www.bluewindsolution.com/>

&copy; 2026 Bluewind Solution Co., Ltd. All rights reserved.
