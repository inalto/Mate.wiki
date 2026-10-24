# Importing

Mate can import notebooks from five other note-taking apps, and open its own `.mate` archives. Mate is not affiliated with any of them. An import creates a new book, or adds pages to a book you choose, and never changes the source file.

## How to import

- **Import notes…** in the Library header, or **More** in the top bar, opens the import dialog.
- Drag a supported file onto the Mate window.
- **Mate archives** (`.mate`) are opened like the other notebook files: double-click one, drop it on the window, or choose it in the import dialog. It becomes a new book in your library. This is how a shared book arrives (see [[Sharing]]).
- Open a supported file with Mate from the file manager (Windows and macOS file associations are set for the extensions below; on Linux they are not registered, because these formats have no MIME types, so use Open with or the import dialog).

The dialog sniffs each file first and lists what it recognised, or why a file was refused. You then choose a new book (the name defaults to the first file's name) or an existing book, and start the import. Several files can go into one book. Progress is shown per file and per page placed. **Cancel import** skips the files not started yet; a file being placed stops after its current page and keeps the pages already placed.

## Pipeline

Parsing never touches storage. Each import runs these steps:

1. **Sniff**: the format is detected from the file's content (magic bytes, zip entry names, plist or protobuf markers). The extension only breaks ties between zip-based formats.
2. **Parse**: the format module reads the file under the limits below and produces a neutral document (sections, pages, strokes, text, images, background, and counts of what was skipped).
3. **Place**: each page is scaled onto a Mate sheet and written in one transaction. Images are stored in the assets folder.

## Formats

| Format | Extensions | Source | Notes |
|---|---|---|---|
| GoodNotes | `.goodnotes` | zip of protobuf index files, pages and attachments | Pressure strokes decoded; text runs reduced to plain text. Pressure (Apple Pencil family) strokes are tested on synthetic data only |
| Notability | `.note` | zip with a binary plist keyed archive (`Session.plist`) | Single note per file; PDFs in the note are counted, not imported |
| OneNote | `.one`, `.onepkg` | section file, or Microsoft cabinet notebook package | Read with `onenote_parser` (MPL-2.0, unmodified) |
| Freenotes | `.freenotes`, `.freenotesv2`, `.freebackup` | zip of protobuf documents; a backup holds several notes | Basic shapes kept; encrypted entries refused with a message |
| Mate archive | `.mate` | zip written by Mate's own export (a whole book) | Not from another app: the format is described in [[Data Model]]. Images and PDFs are included. Every id is re-created, so importing twice makes two copies |
| Samsung Notes | `.sdocx` | zip with `note.note`, `pageIdInfo.dat` and `<id>.page` | Best effort: layout is medium confidence and text is not imported |

### What each format brings across

- **GoodNotes**: page order and size (from the index, the template, or the shared PDF template size), ink with pen, highlighter and pencil styles, text boxes, images, ruled, grid and dotted backgrounds, deleted pages and tombstoned items are left out, canvas boards are fitted to their content.
- **Notability**: one page per note, sized to the note's page width, or to its content when there is no width. Ink with per-stroke width (median of the fractional widths), highlighters (by alpha, and by the behind-text rule), text boxes, images, and line or grid paper spacing.
- **OneNote**: sections are created per section (groups become `Group / Section`), ink strokes with colour and transparency-based highlighters, outline text, images (backgrounds first), and page extent from the source.
- **Freenotes**: one section per note (a backup is one document with several sections), page sizes from the layout, layer order and hidden layers, pencil and highlighter strokes, eraser strokes dropped, text and images, paper templates (ruled, grid, dot), and basic shapes (polylines and closed outlines).
- **Samsung Notes**: pages from `pageIdInfo.dat`, ink strokes with pen and highlighter styles, dark-mode default colour, and images placed on the first page with strokes. Layout offsets are not verified against real files.

## Known gaps

| Not imported | Affects | Why |
|---|---|---|
| Tables | all formats that have them | No table model in Mate import |
| Most shapes | GoodNotes, Notability, Samsung Notes | Counted in the report. Freenotes shapes are imported as outlines, except kinds it does not recognise, which are counted |
| Rich text styling (bold, italic, underline, per-run colour and size) | GoodNotes, OneNote, Notability | Text boxes keep plain text, the first run's size and colour |
| PDF or image page templates | GoodNotes, Notability | Background is plain or ruled; PDF size is used only for page size |
| Typed text | Samsung Notes | Not decoded yet |
| Embedded PDFs and stickers | Notability, GoodNotes | Counted as skipped |
| Image rotation | GoodNotes, Notability | Images are placed unrotated |
| Dark paper | Notability, Samsung Notes | Backgrounds carry no colour |
| Ink inside outlines and rich text | OneNote | Counted as skipped |
| Samsung Notes typed text | Samsung Notes | Not detected at all, so it is not counted in the report either |

### Not yet checked against real files

These parts are implemented from format analysis and tested only on synthetic data. Expect errors until a real sample has been run through the smoke example:

- **GoodNotes pressure strokes** (Apple Pencil family, the most common ink): width and pressure are tested only on hand-built blobs.
- **OneNote ink position**: the container offset added to stroke points is a guess, so strokes may appear shifted down and to the right.
- **Samsung Notes layout**: stroke and image offsets are unverified (medium to low confidence).

The import report lists counts for skipped tables, shapes and other items, and warnings for anything notable (for example an image that could not be read).

## Limits

| Limit | Value |
|---|---|
| Pages per import | 2 000 (the rest are counted as skipped) |
| Elements per page | 5 000 (the rest are counted as skipped, and never read) |
| Points and elements per file | 20 000 000 ink points and 2 000 000 elements; a file past either is refused |
| Points per stroke | 50 000 (longer strokes are skipped) |
| File size, GoodNotes, Notability, Samsung Notes | 100 MiB |
| File size, OneNote | 256 MiB |
| File size, Freenotes | 200 MB |
| Time per file | 60 seconds to read it, then 60 seconds to place its pages; reading that takes longer is stopped, placing that takes longer stops after the current page and keeps the pages placed |
| Zip entries and unpacked bytes | 20 000 entries and 1 GiB unpacked, checked before any entry is read; repeated copies of one picture count against the 1 GiB |
| One Notability data block | 64 MiB |

Files over a limit are refused before parsing, or stopped with a message. Data that is too large to place is left out, and the report says so.

## Re-importing

Each imported page records a fingerprint built from the whole source file and the source page's id. Importing a byte-identical file again into the same book skips its pages and counts them as already imported. A file that has changed or grown is imported again in full: its pages get new fingerprints, so they are added as new pages alongside the earlier ones. Pages from a different file are never treated as duplicates.

If an import fails before its first page is saved, nothing from that import is kept (including its images). If it fails after some pages, those pages stay and the report says the import stopped.

## Testing with real files

Developers can run the smoke example on any file:

```bash
cargo run -p mate-core --example import_smoke -- docs/import-samples/sample.goodnotes
```

It prints the import report as JSON with timings, and exits with status 1 and a readable message on error. Keep personal sample files in `docs/import-samples/`; that folder is gitignored.

## Licence

OneNote import uses [`onenote_parser`](https://crates.io/crates/onenote_parser) 2.1, licensed under the Mozilla Public License 2.0. Mate uses the crate unmodified, as a crates.io dependency. MPL-2.0 applies to that crate's files and does not extend to Mate's own code.
