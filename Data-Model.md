# Data Model

All types live in `crates/mate-core/src/model.rs` (Rust, serde camelCase) and are mirrored by hand in `src/model/types.ts`. Ids are UUID v4 strings; timestamps are RFC 3339 UTC with millisecond precision.

## Hierarchy

```
Bookshelf ("folder", optional grouping; folders nest through parentId)
└── Unit ("book" / notebook)
    └── Section ("chapter")
        └── Page (nestable via parentId / depth)
            └── Element (stroke, shape, text, image, text-box, codespace, graph, slide, table)
```

Every entity carries `createdAt`, `updatedAt`, `deletedAt?` (soft delete) and `version`. Elements also carry `lastWriteId` for a future sync layer.

| Entity | Notable fields |
|---|---|
| Bookshelf | `title`, `icon?`, `color?`, `parentId?`, `order`, `isExpanded` |
| Unit | `title`, `icon?`, `color?`, `isFavourite`, `bookshelfId?`, `isExpanded`, `orderIndex` |
| Section | `unitId`, `title`, `color`, `icon?`, `orderIndex`, `isExpanded` |
| Page | `sectionId`, `parentId?`, `title`, `depth`, `mode` (`canvas` \| `page`), `backgroundConfig`, `pageWidth?`, `pageHeight?`, `thumbnailVersion`, `icon?`, `isFavourite`, `orderIndex` |
| Element | `pageId`, `type`, `points[]`, `color`, `width`, `height?`, `isHighlighter`, `penStyle?`, `imageUrl?`, `shapeType?`, `fillColor?`, `boxWidth?`, `boxHeight?`, `content?` (JSON), `classification?`, `uiGroupId?` |

### Points

`{ x, y, pressure, timestamp, tiltX?, tiltY?, width? }` in **page units**. A sheet is always 1080 units wide (A4 = 1080×1528, Letter 1080×1397, 16:9 1080×1920, 4:3 1080×1440, square 1080×1080; landscape swaps). Pressure defaults to 0.5 when the device reports none.

### Element `content` meta

Type-specific data and optional meta live in the `content` JSON: `zIndex`, `rotation`, `groupId`, `penSharpness`, `inkOpacity`, and (future phases) `equationLatex`, `pdfSourceKey`/`pdfPageIndex`, text/table/graph payloads.

**Line ends.** A shape of type `line` or `arrow` may carry `content.caps = { start, end }`, each one of `none`, `arrow`, `dot`, `bar`. Without `caps`, a `line` has no ends and an `arrow` reads as `start: none, end: arrow` (the legacy arrow is an end arrow), so old files render unchanged and there is no migration. The shape type stays what it was. Dots have radius `max(3, 1.5 × width)`, bars a length of `max(10, 3 × width)`; all of it is part of the outline from `shapeOutline`, so hit-testing, bounds, export and thumbnails agree.

**Media.** Element type `media` (TS `ElementType` and Rust `model::ElementType` match). `imageUrl` holds the asset id, as images do, so asset garbage collection keeps the file; `points[0]` is the top-left anchor and `width` and `height` are the box (as images do); `content` is `{ kind: "audio" | "video", title? }`. Default boxes: audio 320 × 56, video 480 × 270.

**Lock.** Any element may carry `content.locked = true`. A locked element is skipped by every transform, restyle, erase, delete, align, group and lasso or marquee pick. Copies and pastes drop the flag.

**Connectors.** Element type `connector`. `points` holds the two absolute endpoints (always current); `color` and `width` style the line. `content` is `{ mode: "straight" | "curve" | "elbow", source?, target?, caps, dash?, label?, route }`. `source` and `target` are `{ id, side }` with `side` one of `top`, `right`, `bottom`, `left` or `auto`; an end with no binding is free. `caps` are line ends (`none`, `arrow`, `dot`, `bar`, `diamond`). `label` is `{ text, t }` with `t` from 0 to 1 along the path. `route` is the cached routed polyline in page units (curves flattened to 32 segments). The store reroutes connectors in the same history entry as the change that moved an element they are bound to.

**Shape text.** A shape may carry `content.label = { text, fontSize, color, align }`.

**Cards (sticky notes).** A text box may carry `content.card = { background, radius, shadow, border }`: `radius` 0, 8 or 16; `shadow` `none`, `soft` or `paper`; `background` a swatch id (`yellow`, `orange`, `pink`, `green`, `blue`, `purple`, `grey`, `white`) or a colour. A note is a text box with a card.

**Frames.** Element type `frame`: `points[0]` is the top-left corner, `width` and `height` the size, and `content` is `{ title, background?, order }`. Contents are not stored: an element belongs to the smallest frame that contains its centre. `order` sets the presentation sequence (ties break on creation time).

**Mind maps.** Element type `mindmap`: `content` is `{ layout: "left" | "right" | "balance", style: 1 | 2 | 3 | 4, root }` where each node is `{ id, text, children, collapsed?, color? }`. `points[0]` is the root centre. Layout is computed on the fly and not stored. Mind maps and frames ignore `rotation`.

The TypeScript `ElementType` and Rust `model::ElementType` both include `connector`, `frame` and `mindmap`.

**Assets.** Kinds are sniffed from the file content (the `infer` crate; SVG by its `<svg` text), stored under the asset folder by hash, and size-capped per kind:

| Kind | Types | Cap |
|---|---|---|
| Image | png, jpg, webp, gif, svg | 25 MiB |
| PDF | pdf | 50 MiB |
| Audio | mp3 (`audio/mpeg`), m4a (`audio/mp4`), wav, ogg | 256 MiB |
| Video | mp4, webm | 256 MiB |

The asset protocol scope covers the asset folder, and the content security policy has `media-src 'self' asset: http://asset.localhost blob:` so players can load it. See [[Media]].

### Colours

Ink colours are stored as **light-theme hex**. Dark and high-contrast themes remap at render time through a 16-pair table (`#000000↔#FFFFFF`, `#C62828↔#FF3B3B`, …) plus a near-black/near-white flip. See [[Ink Engine]].

## Page geometry

- `canvas` mode: endless; the camera cannot scroll above or left of the origin.
- `page` mode: stacked sheets with `PAGE_GAP = 24`, radius 12, margins top 64 / side 56 / bottom 1200.
- `backgroundConfig`: `{ type: blank | ruled | ruled-no-margin | grid | grid-uniform | dot-grid | custom, spacing, gridColor?, ruleInsetX?, offsetX?, dotRadius }`. Ruled default spacing 40, margin line at `ruleInsetX ?? 96`; grid major lines every 5× spacing.

## Settings

AI and tutor keys (defaults): `aiConsent` null (off), `aiProvider` `anthropic` (any provider id from [[AI Providers]]), `aiModel` empty (the provider default), `aiBaseUrl` empty (the provider's default address; used only for Ollama, LM Studio and Custom), `tutorEnabled` true, `tutorMode` `live`, `tutorUnderlineErrors` true, `correctnessMode` false, `tutorShowChecking` true, `tutorDoubleTapAsk` true, `tutorHoldToAsk` true. The API key is not a setting; it lives in the OS keychain.

Keys added in 1.0.0: `lineCapsPopover` (`true`), `toolbarDock` (`top`, `bottom`, `left` or `right`; default `top`), `speechProvider` (`openai`), `speechModel` (empty), `speechBaseUrl` (empty) and `speechConsent` (null until answered). See [[Settings]] and [[Dictation]].

Other keys added in 0.6.0: `wolframConsent` (default `false`; whether typed maths may be sent to Wolfram|Alpha when asked) and `language` (default `"system"`, or one of `en`, `it`, `es`, `fr`, `de`, `pt`, `ja`, `zh`; see [[Languages]]).

### Keychain accounts

Secrets are kept in the OS keychain (service `com.mate.notes`), never in `settings.json`. Accounts:

| Account | Holds |
|---|---|
| a provider id (`anthropic`, `openai`, `openrouter`, `gemini`, `groq`, `mistral`, `deepseek`, `zai`, `kimi`, `xai`, `together`, `custom`) | The API key for that provider. Ollama and LM Studio use none. |
| `speech:<provider id>` (`speech:openai`, `speech:groq`, `speech:mistral`, `speech:local`, `speech:custom`) | The API key of a speech service ([[Dictation]]). Local and custom keys are optional. |
| `nextcloud` | The Nextcloud sign-in as `server`, `user` and `app password` on three lines ([[Sharing]]) |
| `wolframalpha` | The Wolfram\|Alpha AppID ([[Maths Engines]]) |

`settings.json` in the app data directory, schema version 1, `#[serde(default)]` everywhere so partial or old files load. Highlights (defaults): theme `light`, handedness `right`, library view `recent`, sidebar `split`, default page mode `canvas`, background `ruled`, aspect `a4` portrait, pen `#000000` 4.11 u, highlighter `#FDE047` 20.06 u, eraser `stroke` 20 u, stabilisation 35, palm rejection `high`, scroll `pan`, pinch-to-zoom on, finger action `auto` (Automatic / Draw / Pan), trash retention 30 days, five toolbar presets, up to six recent colours.

## Storage

- `<app_data_dir>/mate.db` — SQLite (WAL). Tables: `bookshelves`, `units`, `sections`, `pages`, `elements`, `schema_version`, plus the schema v2 tutor tables below. `points`, `content`, `classification`, `background_config` are JSON text.
- Schema v2 (tutor), applied by migration after v1:
  - `stroke_group_recognition` — one verdict per (`page_id`, `stroke_group_id`): `element_ids`, `kind` (`math` or `diagram`), `latex`, `description`, `correct` (NULL, true or false), `code`, `domain`, `error_nature`, `hint`, `explanation`, `next_steps`, `focus_span`, `illegible`, `transcription`, `bounds`, `source` (`auto` or `user`), `user_override`, `provider`, `model`, `fts_rowid`, `captured_at`, `created_at`, `updated_at`. Cascades when its page is purged.
  - `recognition_elements` — element → group membership, indexed by element, so an edit invalidates the right verdicts without scanning JSON.
  - `recognition_fts` — FTS5 table (`page_id`, `stroke_group_id`, `content`; unicode61, diacritics removed). A delete trigger removes the row when its verdict goes.
  - `learning_events` — `id`, `page_id`, `stroke_group_id`, `kind` (for example `hint_shown`, `why_shown`, `next_shown`, `override`, `ask`), `payload` JSON, `created_at`. Stays on this machine; the ask text is stored, the answer is not.
  - `page_semantics` — `page_id` (primary key), `summary`, `suggested_title`, `topics` JSON, `content_hash`, `updated_at`.
- Soft delete: `soft_delete(kind, id)` stamps the row and its descendants with one timestamp; `restore` clears exactly that stamp; `list_trash` shows top-most items; `purge_older_than(days)` hard-deletes. Deleting a folder trashes the folder and its subfolders but **detaches** their books (they become unfiled) rather than deleting them. Trash shows only the top-most trashed folder. Restoring a folder whose parent is still in the trash puts it at the root.

### Folders

Since schema v4 a `Bookshelf` row has `parent_id` (null for a top-level folder) with an index. The UI calls these folders; the type keeps the name Bookshelf. A folder can have any depth of subfolders. `upsert_bookshelf` and `move_bookshelf` check in one transaction that the new parent exists, is not deleted, and is neither the folder itself nor one of its descendants; otherwise they fail with `FolderCycle` (shown as "Cannot move a folder into itself"). The v3 to v4 migration keeps existing shelves as top-level folders.
- Limits: 5000 elements per page, 50 000 points per stroke — checked before any write, and enforced again in the frontend store so paste/undo can't exceed them.
- `<app_data_dir>/thumbnails/<pageId>.webp`, `recovery/mate-recovery-<ts>.json`.

## `.mate` archive

A zip: `manifest.json` (`format: "mate-archive"`, `schemaVersion: 1`, `exportedAt`, `app: "Mate"`), `unit.json` (`{unit, sections, pages}`), `pages/<pageId>.json` (elements). Import re-mints every id, remaps `parentId`/`pageId`, resets versions, places the book unshelved at the end and skips elements over the limits (reported). Archives written by a newer schema are rejected. Caps: 512 MiB per book archive, 256 MiB per asset entry (the media limit; images stay at 25 MiB and PDFs at 50 MiB), 64 MiB per JSON entry (`manifest.json`, `unit.json`, `pages/*.json`). Audio and video assets referenced by `imageUrl` travel in the archive like images; on import a `media` element accepts only media assets, other elements only images, and `pdfSourceKey` only PDFs. A book whose archive would exceed 512 MiB cannot be exported: **Download backup** leaves it out and names it in `backup.json` and in Settings, and **Reset local data** refuses to run until that book is exported another way or deleted.
