Use Windows x64 and the .NET SDK version pinned in `global.json`. Run these commands from the project checkout.

```powershell
dotnet restore Shotlink.slnx --locked-mode
dotnet build Shotlink.slnx -c Release --no-restore
dotnet test tests/Shotlink.Tests/Shotlink.Tests.csproj -c Release --no-build --no-restore
dotnet run --project tests/Shotlink.Desktop.SmokeTests -c Release --no-build --no-restore
dotnet run --project src/Shotlink.Desktop -c Release --no-build --no-restore
```

The headless smoke executable checks desktop UI behavior. For native video and audio playback, launch the app with [VLC configured](https://github.com/DeathScytheCoding/shotlink/wiki/Configuration-and-Playback#set-up-vlc-for-preview). Run the Windows checklist in the repository when validating a packaged build.

[Shotlink source repository](https://github.com/DeathScytheCoding/shotlink)
