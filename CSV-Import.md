On the **Shot** tab, choose **Import → CSV…** and select a CSV file. Each data row has exactly three columns in this order.

| Column | Value |
| --- | --- |
| Shot name | Required, with whitespace at the ends trimmed. |
| Notes | Optional text. Quote notes that contain commas or line breaks. Use two quotes for a literal quote inside a quoted field. |
| Minimum clips | Optional non-negative integer. Leave the third cell blank to let one linked clip complete the shot. |

An optional header is recognized when all three headings match known names. This example uses supported headings and leaves the third cell blank on the last row.

```csv
Shot name,Notes,Minimum clips
Wide entrance,"Start on the doorway, then pan left",2
Close-up,"Hold for three seconds",
```

Save the file as UTF-8. The importer supports a UTF-8 BOM and quoted line breaks. Duplicate shot names are skipped case-insensitively and reported. A malformed row or a limit violation rejects the file before adding shots. Limits are 100,000 shot rows, 5,242,880 decoded characters in the file, and 65,536 characters per field.

Use **Import → Cancel CSV import** to stop an import in progress. Cancellation before the database save leaves the project unchanged. If the save already completed, the import reports the saved rows.
