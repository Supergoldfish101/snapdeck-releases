<div align="center">

<img src="snapdeck.png" alt="" width="96">

# Snapdeck

**Record your screen, find the exact frame you want and annotate it or any screenshot.**

<a href="https://github.com/Supergoldfish101/snapdeck-releases/releases/download/v0.3.0/Snapdeck-Setup-0.3.0-x64.exe"><img src="images/download.svg" alt="Download Snapdeck for Windows 11" width="280"></a>

Version 0.3.0 · 5.2 MB installer · [What's new](https://github.com/Supergoldfish101/snapdeck-releases/releases/latest) · [Quick guide](Quick%20guide.txt)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/step-dark.webp">
  <img src="images/step-light.webp" alt="Stepping through a recorded dice roll one frame at a time in Snapdeck's review screen" width="820">
</picture>

<br><br>

</div>

> [!NOTE]
> **The installer is unsigned.** Windows may show an unknown publisher warning. [Check the download](#check-the-download) against the release checksum before running it.

## What it does

**Capture anything.** A whole screen, one window or an area you drag. Add system sound and your microphone, at 15 to 120 fps, in Standard, High quality or Lossless.

**Find the exact frame.** Step with the arrow keys, mark the frames you want and save them all at once. Trim the recording and export it as a video or GIF.

**Keep it private.** Recordings and exports stay on your PC. Once installed, Snapdeck works offline.

### Annotate a screenshot or a single frame

Choose **Annotate** beside Screenshot, or pause a recording and choose **Annotate frame**. Point to a control with an arrow, draw a revision cloud around it, or add a thought bubble with a movable pointer. The recording stays unchanged.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/editor-dark.webp">
  <img src="images/editor-light.webp" alt="Snapdeck editor showing a revision cloud around Area, a thought bubble, an arrow and a highlighted setting" width="820">
</picture>

Use the pen, highlighter, text tool or shapes. **Pick pixel** samples a color from the image. You can move, resize, recolor or delete each mark, and undo or redo changes until you close the editor.

#### Crop before sharing

Drag the handles or enter exact pixel dimensions. **Reset** brings back the full image and any marks outside the crop. Copy the result or save it as PNG, JPEG or WebP. Saved images combine the marks and the picture into one image.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/snapshot-crop-dark.webp">
  <img src="images/snapshot-crop-light.webp" alt="Crop handles and pixel controls around the annotated part of a screenshot" width="640">
</picture>

#### Keep Quick snip fast

**Ctrl+Shift+F8** still copies immediately by default. In **Settings → Screenshots**, choose separately how regular screenshots and Quick snip work. Either can open the editor or show a five-second preview.

In preview mode, clipboard copies contain the original image immediately. Click the preview to edit before saving. Choose **Open editor** if you want to crop before anything goes on the clipboard.

### Crop after you record

Draw a crop over the recording and it applies to every frame, video and copy. Reset it any time; the original stays intact.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/crop-dark.webp">
  <img src="images/crop-light.webp" alt="Cropping a recording down to just the dice" width="640">
</picture>

### Show your clicks

Pointer effects put a ring around the pointer that reacts to clicks and scrolling, with an optional trail. Choose from five colors and three sizes. They appear in recordings, never in screenshots, and are off by default.

<img src="images/pointer-effects.webp" alt="The pointer effects preview, showing the ring change for moves, clicks and scrolling" width="560">

### Pick a screen, or shrink out of the way

Choose a display by where it sits on your desk. When you need the room, collapse Snapdeck to a small bar that docks to any edge or corner and can stay on top.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/capture-dark.webp">
  <img src="images/capture-light.webp" alt="The Capture screen with two displays, quality, frame rate and audio settings" width="640">
</picture>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/widget-dark.webp">
  <img src="images/widget-light.webp" alt="Snapdeck collapsed to a small bar with Record, Screenshot and New area buttons" width="420">
</picture>

## Shortcuts

| Anywhere | | While reviewing | |
| --- | --- | --- | --- |
| Quick snip (copy by default) | <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>F8</kbd> | Step one frame | <kbd>←</kbd> <kbd>→</kbd> |
| Start or stop recording | <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>F9</kbd> | Play or pause | <kbd>Space</kbd> |
| Pause or resume | <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>F10</kbd> | Mark a frame | <kbd>M</kbd> |
| Add a bookmark | <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>F11</kbd> | Set trim start or end | <kbd>I</kbd> <kbd>O</kbd> |

You can change the global shortcuts in Settings. In the editor, use **Ctrl+Z** and **Ctrl+Y** to undo and redo, **Delete** to remove the selected mark, and **Ctrl+C** or **Ctrl+S** to copy or save the image after typing.

## Save as

| | Formats |
| --- | --- |
| Screenshots and frames | PNG, JPEG, WebP |
| Video | MP4, lossless MKV |
| Animation | GIF (silent) |

## Install or update

1. Close Snapdeck if it's running.
2. Run the setup file. It installs for your Windows account and updates an existing copy in place.
3. Stay online for this step: setup downloads about 37 MB of [FFmpeg tools](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) from GitHub and verifies them.

Snapdeck needs **Windows 11 x64**.

### Check the download

Every release includes a `.sha256` file. Run this in PowerShell in your download folder and compare the result with that file:

```powershell
Get-FileHash .\Snapdeck-Setup-0.3.0-x64.exe -Algorithm SHA256
```

### Uninstall

Go to **Settings → Apps → Installed apps → Snapdeck → Uninstall**. Your preferences, sessions and exported files stay on your PC. Unless you chose another folder, sessions are in `%LOCALAPPDATA%\Snapdeck\Sessions`.

## Good to know

- Actual frame rates depend on your display, graphics card and storage. A still or slow source can produce repeated frames.
- Pointer effects can lower the frame rate at high resolutions.
- System sound and microphone share one stereo track when both are on.
- Prefer a light or dark look? Choose **Porcelain** or **Graphite** in Settings.

More apps at [l33.ca](https://l33.ca).
