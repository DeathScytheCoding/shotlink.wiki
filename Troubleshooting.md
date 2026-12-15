| Symptom | What to check |
| --- | --- |
| Shotlink does not start from the ZIP | Extract the entire Windows x64 ZIP to a writable folder and run `Shotlink.Desktop.exe` there. Check the package hash against the release's published digest. |
| Player says VLC is unavailable | Confirm VLC 3.x x64, its DLLs and plugins, and the [configured folder](https://github.com/DeathScytheCoding/shotlink/wiki/Configuration-and-Playback#set-up-vlc-for-preview). Restart Shotlink after changing the override. |
| A clip is listed but fails to play | Confirm the path is approved and the file opens locally. Check the container and codec against the installed VLC version. MXF can still be organized and exported. |
| Duration, resolution, or codec is blank or stale | Check that `ffprobe.exe` runs, review `FFPROBE_PATH` or `PATH`, restart Shotlink, and use **Link → Refresh**. |
| A shot disappeared from the list | Clear search and status or missing-media filters. On **Link**, check whether **View → Show Shots** is enabled. |
| A linked clip is missing, blocked, or ambiguous | Check the drive or folder, approve the appropriate media root, or [review relink matches](https://github.com/DeathScytheCoding/shotlink/wiki/Projects-and-Backups#approve-and-relink-media). |
| A folder export skipped clips | Review the summary for missing, blocked, ambiguous, or unreadable sources. Check destination space and permissions. Complete copies remain after cancellation. |
| A JSON manifest shows null paths or notes | Check the selected [privacy preset](https://github.com/DeathScytheCoding/shotlink/wiki/Exports#export-a-json-manifest) and the clip's status fields. |
| A project upgrade failed | Preserve the original and any recovery copy shown by Shotlink. Open the backup with the previous compatible build. |

## Report an issue

Include the version from **Help → About Shotlink**, your Windows version, steps to reproduce, and expected and actual results. For preview problems, include the VLC version and the clip's container and codec if known. Reproduce with shareable or synthetic footage when possible, and review logs for private details before attaching them.

Use [GitHub Issues](https://github.com/DeathScytheCoding/shotlink/issues) for ordinary bugs. For security reports, use **Security → Report a vulnerability** if it is enabled. Keep sensitive details out of public issues.
