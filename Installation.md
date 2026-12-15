## Requirements

- A Windows x64 PC. The portable package includes the .NET runtime and SQLite. It runs without the .NET SDK.
- Optional VLC 3.x for Windows x64 for **View → Player**.
- Optional FFprobe for clip duration, resolution, and codec.

## Install the portable build

1. Check [GitHub Releases](https://github.com/DeathScytheCoding/shotlink/releases) for the Windows x64 ZIP. If no asset is listed, you can [build from source](https://github.com/DeathScytheCoding/shotlink/wiki/Build-from-Source).
2. Compare the ZIP's SHA-256 with the checksum published for that exact release. In PowerShell, substitute your ZIP path in the command below.
3. Extract the entire ZIP into a folder you can write to. Run **Shotlink.Desktop.exe** from the extracted folder and keep the accompanying files beside it.
4. Choose **File → New Project** or **File → Open Project…**. Keep projects and footage outside the app folder.

```powershell
Get-FileHash -LiteralPath '.\Shotlink-win-x64.zip' -Algorithm SHA256
```

Use [Configuration and Playback](https://github.com/DeathScytheCoding/shotlink/wiki/Configuration-and-Playback) to set up the optional tools. Organization, linking, and export work without either tool.

## Update or remove

Extract an update into a separate folder. Keep the prior build and a closed-project backup until the new version opens the project successfully. To remove the portable application, close it and delete the extracted app folder. Projects and footage saved elsewhere remain available. See [Projects and Backups](https://github.com/DeathScytheCoding/shotlink/wiki/Projects-and-Backups).
