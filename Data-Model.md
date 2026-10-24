# Data Model

All types live in `crates/mate-core/src/model.rs` (Rust, serde camelCase) and are mirrored by hand in `src/model/types.ts`. Ids are UUID v4 strings; timestamps are RFC 3339 UTC with millisecond precision.

## Hierarchy

```
Bookshelf (optional grouping, "shelf")
└── Unit ("book" / notebook)
    └── Section ("chapter")
        └── Page (nestable via parentId / depth)
            └── Element (stroke, shape, text, image, text-box, codespace, graph, slide, table)
```

Every entity carries `createdAt`, `updatedAt`, `deletedAt?` (soft delete) and `version`. Elements also carry `lastWriteId` for a future sync layer.

| Entity | Notable fields |
|---|---|
| Bookshelf | `title`, `icon?`, `color?`, `order`, `isExpanded` |
| Unit | `title`, `icon?`, `color?`, `isFavourite`, `bookshelfId?`, `isExpanded`, `orderIndex` |
| Section | `unitId`, `title`, `color`, `icon?`, `orderIndex`, `isExpanded` |
| Page | `sectionId`, `parentId?`, `title`, `depth`, `mode` (`canvas` \| `page`), `backgroundConfig`, `pageWidth?`, `pageHeight?`, `thumbnailVersion`, `icon?`, `isFavourite`, `orderIndex` |
| Element | `pageId`, `type`, `points[]`, `color`, `width`, `height?`, `isHighlighter`, `penStyle?`, `imageUrl?`, `shapeType?`, `fillColor?`, `boxWidth?`, `boxHeight?`, `content?` (JSON), `classification?`, `uiGroupId?` |

### Points

`{ x, y, pressure, timestamp, tiltX?, tiltY?, width? }` in **page units**. A sheet is always 1080 units wide (A4 = 1080×1528, Letter 1080×1397, 16:9 1080×1920, 4:3 1080×1440, square 1080×1080; landscape swaps). Pressure defaults to 0.5 when the device reports none.

### Element `content` meta

Type-specific data and optional meta live in the `content` JSON: `zIndex`, `rotation`, `groupId`, `penSharpness`, `inkOpacity`, and (future phases) `equationLatex`, `pdfSourceKey`/`pdfPageIndex`, text/table/graph payloads.

### Colours

Ink colours are stored as **light-theme hex**. Dark and high-contrast themes remap at render time through a 16-pair table (`#000000↔#FFFFFF`, `#C62828↔#FF3B3B`, …) plus a near-black/near-white flip. See [[Ink Engine]].

## Page geometry

- `canvas` mode: endless; the camera cannot scroll above or left of the origin.
- `page` mode: stacked sheets with `PAGE_GAP = 24`, radius 12, margins top 64 / side 56 / bottom 1200.
- `backgroundConfig`: `{ type: blank | ruled | ruled-no-margin | grid | grid-uniform | dot-grid | custom, spacing, gridColor?, ruleInsetX?, offsetX?, dotRadius }`. Ruled default spacing 40, margin line at `ruleInsetX ?? 96`; grid major lines every 5× spacing.

## Settings

AI and tutor keys (defaults): `aiConsent` null (off), `aiProvider` `anthropic` (any provider id from [[AI Providers]]), `aiModel` empty (the provider default), `aiBaseUrl` empty (the provider's default address; used only for Ollama, LM Studio and Custom), `tutorEnabled` true, `tutorMode` `live`, `tutorUnderlineErrors` true, `correctnessMode` false, `tutorShowChecking` true, `tutorDoubleTapAsk` true, `tutorHoldToAsk` true. The API key is not a setting; it lives in the OS keychain.

Other keys added in 0.6.0: `wolframConsent` (default `false`; whether typed maths may be sent to Wolfram|Alpha when asked) and `language` (default `"system"`, or one of `en`, `it`, `es`, `fr`, `de`, `pt`, `ja`, `zh`; see [[Languages]]).

### Keychain accounts

Secrets are kept in the OS keychain (service `com.mate.notes`), never in `settings.json`. Accounts:

| Account | Holds |
|---|---|
| a provider id (`anthropic`, `openai`, `openrouter`, `gemini`, `groq`, `mistral`, `deepseek`, `zai`, `kimi`, `xai`, `together`, `custom`) | The API key for that provider. Ollama and LM Studio use none. |
| `nextcloud` | The Nextcloud sign-in as `server`, `user` and `app password` on three lines ([[Sharing]]) |
| `wolframalpha` | The Wolfram\|Alpha AppID ([[Maths Engines]]) |

`settings.json` in the app data directory, schema version 1, `#[serde(default)]` everywhere so partial or old files load. Highlights (defaults): theme `light`, handedness `right`, library view `recent`, sidebar `split`, default page mode `canvas`, background `ruled`, aspect `a4` portrait, pen `#000000` 4.11 u, highlighter `#FDE047` 20.06 u, eraser `stroke` 20 u, stabilisation 35, palm rejection `high`, scroll `pan`, pinch-to-zoom on, draw-with-finger off, trash retention 30 days, five toolbar presets, up to six recent colours.

## Storage

- `<app_data_dir>/mate.db` — SQLite (WAL). Tables: `bookshelves`, `units`, `sections`, `pages`, `elements`, `schema_version`, plus the schema v2 tutor tables below. `points`, `content`, `classification`, `background_config` are JSON text.
- Schema v2 (tutor), applied by migration after v1:
  - `stroke_group_recognition` — one verdict per (`page_id`, `stroke_group_id`): `element_ids`, `kind` (`math` or `diagram`), `latex`, `description`, `correct` (NULL, true or false), `code`, `domain`, `error_nature`, `hint`, `explanation`, `next_steps`, `focus_span`, `illegible`, `transcription`, `bounds`, `source` (`auto` or `user`), `user_override`, `provider`, `model`, `fts_rowid`, `captured_at`, `created_at`, `updated_at`. Cascades when its page is purged.
  - `recognition_elements` — element → group membership, indexed by element, so an edit invalidates the right verdicts without scanning JSON.
  - `recognition_fts` — FTS5 table (`page_id`, `stroke_group_id`, `content`; unicode61, diacritics removed). A delete trigger removes the row when its verdict goes.
  - `learning_events` — `id`, `page_id`, `stroke_group_id`, `kind` (for example `hint_shown`, `why_shown`, `next_shown`, `override`, `ask`), `payload` JSON, `created_at`. Stays on this machine; the ask text is stored, the answer is not.
  - `page_semantics` — `page_id` (primary key), `summary`, `suggested_title`, `topics` JSON, `content_hash`, `updated_at`.
- Soft delete: `soft_delete(kind, id)` stamps the row and its descendants with one timestamp; `restore` clears exactly that stamp; `list_trash` shows top-most items; `purge_older_than(days)` hard-deletes. Deleting a shelf **detaches** its books (they become unshelved) rather than deleting them.
- Limits: 5000 elements per page, 50 000 points per stroke — checked before any write, and enforced again in the frontend store so paste/undo can't exceed them.
- `<app_data_dir>/thumbnails/<pageId>.webp`, `recovery/mate-recovery-<ts>.json`.

## `.mate` archive

A zip: `manifest.json` (`format: "mate-archive"`, `schemaVersion: 1`, `exportedAt`, `app: "Mate"`), `unit.json` (`{unit, sections, pages}`), `pages/<pageId>.json` (elements). Import re-mints every id, remaps `parentId`/`pageId`, resets versions, places the book unshelved at the end and skips elements over the limits (reported). Archives written by a newer schema are rejected. Caps: 512 MiB archive, 64 MiB per entry (uncompressed).
