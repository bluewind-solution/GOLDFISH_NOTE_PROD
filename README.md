<p align="center">
  <img src="assets/goldfish.png" alt="Goldfish Note icon" width="128" height="128">
</p>

<h1 align="center">Goldfish Note</h1>

<p align="center">
  <b>Capture, record and mark up your screen.</b><br>
  A Windows and macOS app by <a href="https://www.bluewindsolution.com/">Bluewind Solution Co., Ltd.</a>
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

Goldfish Note takes screenshots, records screen video with sound, and gives you a note where you can draw, write and arrange pictures. Everything stays on your own computer.

## See it

<p align="center">
  <img src="assets/screenshot-start.png" alt="Goldfish Note start window with the Screenshot tab selected" width="270">
  &nbsp;&nbsp;
  <img src="assets/screenshot-video.png" alt="Goldfish Note start window with the Video tab selected" width="270">
</p>

<p align="center"><sub>The start window (Windows). Pick <b>Screenshot</b> or <b>Video</b>, choose <b>Full screen</b>, <b>Region</b> or <b>Window</b>, then click the big button.</sub></p>

<p align="center">
  <img src="assets/screenshot-editor.png" alt="Goldfish Note editor with a blank note: pen, highlighter, eraser, fill, line, arrow, rectangle, ellipse and text tools, colors, Copy and Save" width="640">
</p>

<p align="center"><sub>The editor opens after a capture, or with <b>New blank note</b>. Draw, write, add arrows and pictures, then <b>Copy</b> or <b>Save</b>.</sub></p>
<p align="center">
  <a href="assets/tutorial-screenshot.png"><img src="assets/tutorial-screenshot.png" alt="Tutorial page: take a screenshot in five steps" width="400"></a>
  &nbsp;
  <a href="assets/tutorial-video.png"><img src="assets/tutorial-video.png" alt="Tutorial page: record a video in five steps" width="400"></a>
</p>

<p align="center"><sub>The tutorial that opens the first time you start the app. Click a picture to enlarge it.</sub></p>
## Download

Click the **Download for Windows** or **Download for macOS** link at the top of this page to get the current installer right away: `GoldfishNote-Setup-<version>.exe` for Windows, `GoldfishNote-macOS-<version>.dmg` for macOS. Release notes and older versions are on the **[Releases page](https://github.com/bluewind-solution/GOLDFISH_NOTE_PROD/releases)**.

This repository only holds the installer files. It does not contain the source code.

## Requirements

### Windows

- Windows 10 or Windows 11, 64-bit
- About 400 MB of free disk space
- Nothing else to install: the .NET runtime and the video recorder are included
- A microphone is optional (only for recording your voice)

### macOS

- macOS 15 (Sequoia) or newer, on an Intel Mac or an Apple silicon Mac
- About 50 MB of free disk space
- Nothing else to install
- A microphone is optional (only for recording your voice)

## Install

### Windows

1. Download `GoldfishNote-Setup-<version>.exe` from the release page and run it.
2. Choose who can use it:
   - **Just me**: no administrator rights needed. Installs in `%LOCALAPPDATA%\Programs\Goldfish Note`. Updates install quietly.
   - **Everyone who uses this computer**: installs in `Program Files`. Windows asks for administrator permission, also for every update.
3. Tick "Desktop shortcut" if you want one, then finish. A Start menu entry is always created.

To remove it, use Windows Settings, Apps, "Goldfish Note", Uninstall.

### macOS

1. Download `GoldfishNote-macOS-<version>.dmg` from the release page and open it.
2. Drag **Goldfish Note** onto the **Applications** folder, then open it from Applications.
3. The first time you capture the screen, macOS asks for permission. Open **System Settings, Privacy & Security, Screen & System Audio Recording**, turn on **Goldfish Note**, then quit Goldfish Note and open it again. For voice recording, also allow the **Microphone** when macOS asks.

The app is signed by Bluewind Solution and notarized by Apple, so it opens with a normal double-click. To remove it, drag Goldfish Note from Applications to the Trash.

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
- **Rectangle and Ellipse** can be an outline or a solid shape with its own fill color. The fill bucket recolors the inside or the edge, depending on where you click.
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

### Languages and tutorial

- Goldfish Note speaks English, Thai, Japanese, Vietnamese, French, Spanish, German and Chinese (Simplified and Traditional). Pick one with the language button (EN, TH, ...) next to the version number. It is used after the app restarts.
- A short tutorial opens the first time you start the app. Click the **?** button next to the version number to see it again.

### Updates

Goldfish Note looks for a new version a few seconds after it starts, and when you click **Check for updates**. If there is one, an orange bar appears. You click **What's new**, then **Update now**. The setup is downloaded, checked with a SHA-256 code, installed quietly, and the app starts again. Nothing is installed without your click.

On macOS, Goldfish Note does not check for updates yet. To update, download the newest `GoldfishNote-macOS-<version>.dmg` from this page and replace the app in Applications.

## Keyboard shortcuts

### Windows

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

### macOS

| Keys | Action |
| --- | --- |
| Control+Shift+R | Stop a video recording (works from any program) |
| Command+Z / Shift+Command+Z | Undo / redo |
| Command+S | Save as PNG or JPG |
| Command+C | Copy the note as a picture |
| Command+V | Paste a picture or picture files |
| Command+B / I / U | Bold / italic / underline for the selected text |
| Delete | Delete the selected item |
| Esc | Deselect |
| Command + mouse wheel, or pinch | Zoom |

## Privacy

- No account, no sign-in, no ads.
- Your screenshots, videos and notes are never uploaded. They stay on your PC.
- The only network use is the update check and the update download. The macOS version does not use the network at all.

## Where files are

| What | Where |
| --- | --- |
| Videos (Windows) | `Videos\GoldfishNote` |
| Videos (macOS) | `Movies/GoldfishNote` |
| Saved pictures (Windows) | the folder you choose (the Save window starts in `Pictures\GoldfishNote`) |
| Saved pictures (macOS) | the folder you choose (the Save window starts in `Pictures/GoldfishNote`) |
| Your last text font and size (Windows) | `%APPDATA%\GoldfishNote\text-style.json` |
| Your last text font and size, and the language (macOS) | the app preferences, `~/Library/Preferences/com.bluewindsolution.goldfishnote.plist` |

## Third-party software

Goldfish Note includes these programs:

| Name | Used for | License |
| --- | --- | --- |
| [FFmpeg](https://ffmpeg.org/) (a "full" build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) | Recording video | GNU GPL version 3 |
| [NAudio](https://github.com/naudio/NAudio) | Recording sound | MIT |
| .NET runtime | Running the app | MIT |

FFmpeg is separate software with its own license. Its source code and license text are available from [ffmpeg.org](https://ffmpeg.org/download.html) and [gyan.dev](https://www.gyan.dev/ffmpeg/builds/).

The macOS version contains no third-party software. It uses only frameworks that are part of macOS.

## About

Goldfish Note is made by **Bluewind Solution Co., Ltd.**, a software engineering and IT consulting company in Thailand, founded in 2012.
Website: <https://www.bluewindsolution.com/>

&copy; 2026 Bluewind Solution Co., Ltd. All rights reserved.
