## Set up VLC for preview

1. Install [VLC 3.x for Windows x64](https://www.videolan.org/vlc/download-windows.html).
2. Open Shotlink and choose **View → Player**. Select a clip on **Link** or **Media** to preview it. Use play, pause, stop, seek, volume, and mute in the player window.
3. If VLC is in a custom location, set `SHOTLINK_VLC_DIR` to the absolute **directory** containing `libvlc.dll`, `libvlccore.dll`, and the `plugins` folder. The override takes precedence over the default, `%ProgramFiles%\VideoLAN\VLC`. Restart Shotlink after changes.

Preview uses software decoding. MP4, MOV, M4V, MKV, WebM, and AVI can play when the installed VLC codecs support the file. MXF is supported for organization and export. Leaving **Link** or **Media** for **Shot** or **Transfer** stops preview.

## Set up FFprobe for metadata

1. Install a [Windows FFmpeg build](https://ffmpeg.org/download.html#build-windows) that includes `ffprobe.exe`.
2. Set `FFPROBE_PATH` to the absolute path of `ffprobe.exe`, or add its containing directory to your Windows `PATH`. Shotlink checks the configured file first, then searches absolute directories on `PATH`.
3. Restart Shotlink. On **Link**, choose **Refresh** to read metadata for files already in your project.

FFprobe reads duration, frame dimensions, and codec. New files can be added with those fields blank. A per-file failure or 30-second timeout lets the scan continue. A failed refresh may leave previously measured values marked stale for unchanged files.

## Set paths from PowerShell

From the extracted Shotlink folder, substitute your installed paths.

```powershell
$env:SHOTLINK_VLC_DIR = 'D:\Apps\VLC'
$env:FFPROBE_PATH = 'D:\Apps\ffmpeg\bin\ffprobe.exe'
.\Shotlink.Desktop.exe
```

These variables apply to the current PowerShell session and the app it launches. To keep them for future launches, set them in your Windows user environment variables.

## Appearance and layout

Use **View** to switch between light and dark themes, show the media files or shots panes, and reset the layout.
