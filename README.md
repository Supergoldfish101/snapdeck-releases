<img src="snapdeck.png" alt="" width="84">

# Snapdeck

Take a screenshot, record a screen, window or region, and save the exact frames you want. Snapdeck runs on **Windows 11 x64** and keeps your recordings on your PC.

**[Download Snapdeck 0.2.1](https://github.com/Supergoldfish101/snapdeck-releases/releases/download/v0.2.1/Snapdeck-Setup-0.2.1-x64.exe)** · [Releases and checksums](https://github.com/Supergoldfish101/snapdeck-releases/releases) · [Quick guide](Quick%20guide.txt)

## Install or update

Close Snapdeck and run the setup file. It installs for the current Windows user and updates an existing installation in place. Setup needs an internet connection to download about 37 MB of [FFmpeg tools](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) from GitHub and verify their SHA-256 checksum. Once installed, Snapdeck works offline.

The installer is unsigned. Windows may show an unknown publisher warning. To check the file, run the following command in PowerShell in your download folder and compare the result with the SHA-256 file attached to the same release.

```powershell
Get-FileHash .\Snapdeck-Setup-0.2.1-x64.exe -Algorithm SHA256
```

## Appearance

Choose **Porcelain** or **Graphite** in Settings. The numbered display diagram in Capture lets you select a screen by its position on your desk.

## Startup and widget

In **Settings**, choose whether Snapdeck starts with Windows, starts minimized to the system tray, or opens in widget mode. These options are independent. With both tray and widget mode enabled, clicking the tray icon opens the widget.

Use the double arrows in the upper-right corner to collapse the app or expand the widget. The blue pin keeps the widget above other windows. Click it again to unpin. **Hide** sends Snapdeck to the tray.

The minibar starts at the top center. Drag the grip or title toward a screen edge and release to dock at a corner or edge midpoint. Release farther from the edges to leave it wherever you like. Snapdeck remembers the minibar and main window positions independently, including when they live on different displays. You can also right-click the tray icon and choose **Toggle widget**.

## Capture

- **Ctrl+Shift+F8** copies a dragged area to the clipboard. For other targets or to save a file, choose **Screenshot** in the app.
- **Area** opens a floating widget for recording, screenshots and choosing a new area.
- **Ctrl+Shift+F9** starts or stops a recording. **Ctrl+Shift+F10** pauses or resumes. **Ctrl+Shift+F11** adds a bookmark.
- Choose Standard, High quality or Lossless at 15, 30, 60 or 120 fps. Actual performance depends on the display, GPU and storage. Static or slow sources can produce repeated frames.
- System sound and microphone are optional. When both are on they share one stereo track.

## Pointer effects

Choose **Capture → Recording → Pointer effects** to preview a ring around the Windows pointer. Pick from five colors, three sizes and four trail settings. Left and right clicks point the ring toward the pressed side. The middle button turns it into a diamond. Scrolling adds a directional arrow.

The effect appears in recordings and frames exported from them. Standalone screenshots omit the pointer. Effects are optional and can lower the frame rate at high resolutions.

## Review

Step one frame at a time with the arrow keys. Use **M** to mark frames for batch export, **I** and **O** to trim, and **Crop** to reframe the recording. You can reset the crop at any time. Choose **Close session** to keep or discard the working files.

| Save as | Formats |
| --- | --- |
| Screenshot or selected frames | PNG, JPEG, WebP |
| Video or animation | MP4, lossless MKV, silent GIF |

To uninstall, choose **Settings → Apps → Installed apps → Snapdeck → Uninstall**. Preferences, sessions and exported files stay on your PC. By default, session files are in `%LOCALAPPDATA%\Snapdeck\Sessions`.
