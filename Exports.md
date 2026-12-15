On **Transfer**, choose a handoff that fits what the recipient needs. Both exports follow the project's shot order and work with linked clips across the project. The JSON manifest is a data record. Copy to Folders makes media copies. XML, AAF, EDL, and native Resolve bin export are outside the 1.0 scope.

## Export a JSON manifest

1. Choose **Export → Export to Shotlink Bin Manifest (.json)**.
2. Choose a preset and save the JSON file.

| Preset | What the JSON includes |
| --- | --- |
| **Sharing preset** | Project and shot names, clip filenames, known metadata, and relative paths for eligible media inside the project folder. Shot notes are omitted and external, blocked, or ambiguous paths are redacted. |
| **Full details** | Shot notes and absolute path details where available. Use it for trusted recipients and workflows that need local paths. |

Review the exported JSON before sharing. Shot names, clip filenames, project details, and relative folders can still identify a shoot. Missing files remain listed, with separate fields for missing, blocked, ambiguous, and redacted paths. See the [Manifest Schema](https://github.com/DeathScytheCoding/shotlink/wiki/Manifest-Schema) for fields and an example.

## Copy linked footage to folders

1. Choose **Copy to Folders**.
2. Choose a destination and enter an export title. Review the estimated copy size before starting.
3. Check the summary for copied clips, missing files, collisions, and errors. If you cancel, copies that finished remain available.

Shotlink creates a root folder named for the export and a folder under it for each shot with files to copy.

```text
<destination>/<export title>/
    Wide entrance/
        C0001.mov
    Close-up/
        C0142.mp4
```

Invalid folder-name characters are replaced. If the export root already exists, Shotlink chooses a numeric suffix. It preserves existing files when clip names collide. For example, a second `C0001.mov` can become `C0001.mov - 1.mov`. Missing, unapproved, or ambiguous sources are skipped, and an individual copy error is reported while other copies continue. Source media stays where it is.
