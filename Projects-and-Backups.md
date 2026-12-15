## Open, save, and make a copy

Use **File → New Project**, **Open Project…**, or **Open Recent**. A `.shotlink` file is an SQLite database holding shots, notes, clip links, source paths, and available metadata. Shotlink supports project databases up to 512 MiB. Source footage stays at its original location.

Use **File → Save** or **Save Project As…** when you want a separate project file. After making a copy, reopen it and check the media paths before moving the original project or footage.

| Action | Shortcut |
| --- | --- |
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save | `Ctrl+S` |
| Save Project As | `Ctrl+Shift+S` |
| Close project | `Ctrl+W` |

## Approve and relink media

When opening a received project, review the requested media locations. Approve roots you trust. You can decline and still inspect the shot list. A blocked path needs approval, a missing path was checked and had no file, and an ambiguous match needs a choice.

1. On **Link**, choose **Relink Missing…** and select the folder that contains the moved footage.
2. Review proposed matches. Check duplicate filenames in particular, and choose a match when the app presents more than one candidate.
3. Apply the selections, then save and reopen to confirm the expected footage is linked. Existing shot associations are preserved.

## Back up and restore

1. Save and close Shotlink before copying its project file.
2. Back up the `.shotlink` file and source footage separately. A [JSON manifest](https://github.com/DeathScytheCoding/shotlink/wiki/Exports#export-a-json-manifest) is a reference record. **Copy to Folders** delivers copies of linked clips.
3. Restore the backed-up project and footage. Use original media locations where practical, or relink the moved footage.
4. Before upgrading, keep a project backup and the previous app build. If an upgrade fails, keep any recovery copy named by Shotlink and open it with the previous compatible version.

Recent-project history is stored at `%APPDATA%\Shotlink\recent-projects.json`. Logs are stored in `%LOCALAPPDATA%\Shotlink\logs` when available. Review both project files and logs for private details before sharing.
