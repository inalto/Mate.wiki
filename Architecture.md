# Architecture

```
┌──────────────────────────── desktop window (Tauri 2) ────────────────────────────┐
│  WebView (React 19 + TypeScript, Vite)                                           │
│   routes/  Home · Library · Trash · Settings · Editor                             │
│   canvas/  camera · background · input · snapshot cache · CanvasView             │
│   ink/     normalize · stabilize · strokePoints · capsuleRuns · resample · render │
│   tools/   eraser · lasso · history · spatialIndex · zorder                       │
│   stores/  notebook · settings · editor (per pane) · tabs                        │
│   ipc/     typed `invoke` wrappers  ──────────────┐  elementsQueue (write-behind) │
└───────────────────────────────────────────────────┼──────────────────────────────┘
                                                    │ Tauri IPC (JSON / raw bytes)
┌───────────────────────────────────────────────────┼──────────────────────────────┐
│  src-tauri (Rust)  commands/ notebook · elements · settings · thumbnails ·        │
│                              export · archive · lifecycle                        │
│                    state.rs  AppState { Storage, Settings, data_dir, CloseGate } │
├──────────────────────────────────────────────────────────────────────────────────┤
│  crates/mate-core (pure Rust, no Tauri)                                          │
│   model.rs · geometry.rs · settings.rs · archive.rs · storage/ (rusqlite, WAL)   │
└──────────────────────────────────────────────────────────────────────────────────┘
                 <app_data_dir>/mate.db · settings.json · thumbnails/ · recovery/
```

## Principles

- **Local-first.** Every write goes to SQLite on this machine first. The only network path is the optional AI tutor (Phase 3), which makes no call until the user gives consent and saves a key. The schema keeps `created_at`, `updated_at`, `deleted_at`, `version` and `last_write_id` on every row so a sync layer can be added later without a migration.
- **The frontend never touches disk.** All persistence goes through `src/ipc/*.ts` wrappers over Tauri commands. SQLite, settings, thumbnails, exports and recovery files are written by Rust.
- **Core is testable without a window.** `mate-core` has no Tauri dependency; its storage, model, settings and archive code is unit-tested with `cargo test`.
- **Pen first.** The canvas uses pointer capture, coalesced and predicted events, a static snapshot bitmap plus a live interaction layer, so a stroke is drawn on the frame it arrives.

## Frontend layers

| Layer | Responsibility |
|---|---|
| `routes/` | Screens. `Editor` mounts one or two `CanvasView` panes (split view) and the chrome. |
| `components/` | Shell, sidebar, tabs, top bar, toolbar, preset menu, selection bar, dialogs, toast. |
| `stores/` | zustand stores. `notebook` (tree + trash), `settings`, `tabs`, `editor` (one instance per pane via `createEditorStore()`; `useFocusedEditor()` targets the focused pane), `tutor` (open card, reveal steps, card actions). |
| `tutor/` | AI tutor pipeline: stroke segmentation, group manager (settle and retry schedule), capture to PNG, context lines, verdict mapping, `pipeline.ts` (one check), `useTutor` (per-pane session, publishes `useTutorViews`), `overlay.ts` (markers, hit test, hover label), `TutorCard`. |
| `practice/` | Placing generated practice questions on a new page as one undo step. |
| `canvas/` | Camera math, background pattern generation, pointer adapter (palm rejection, pen buttons, pinch), `SnapshotCache`, gesture handling, stroke commit pipeline, tool interactions. |
| `ink/` | Pure geometry: point normalisation, stabiliser, pen parameters, capsule runs, resampling, theme ink colour map, `renderStroke`. No React. |
| `tools/` | Pure editing logic: eraser (whole/partial), lasso, history (undo/redo), spatial index, z-order. |
| `ipc/` | One async wrapper per Tauri command, plus `elementsQueue` — a coalescing write-behind queue (150 ms debounce, 200-item cap, deletes before upserts, per-page retry, `flushAll()` for close). |
| `export/` | `scene.ts` (shared drawing of background + elements for a region), `renderToCanvas`, `renderToSvg`, `exportPage`. Thumbnails reuse `scene.ts`. |
| `lifecycle/` | Safe-close handshake with Rust and the restart-recovery card. |

## Rust side

- **Commands** are thin: lock `AppState.storage`, call into `mate-core`, map errors to `String`. Long operations (dialogs, archive import, file writes) run in `spawn_blocking`.
- **`CloseGate`** (`commands/lifecycle.rs`) is a pure state machine for the close handshake: on `CloseRequested` the window is held, JS is asked to flush, an 8 s watchdog cancels, and the gate *fails open* if the frontend never acknowledges (so a dead webview can still be closed).
- **Storage** (`crates/mate-core/src/storage/`): ordered migrations `schema.sql` (v1) and `schema_v2.sql` (tutor tables) tracked in a `schema_version` table; WAL for file-backed databases; soft delete cascades by a shared timestamp so `restore` brings back exactly what was trashed together; limits (5000 elements/page, 50 000 points/stroke) are validated before any write.

## AI tutor (Rust side)

- `crates/mate-core/src/ai/`: `provider.rs` (the `Provider` trait, `AiError`), `anthropic.rs` and `openai.rs` (HTTP, 30 s timeout, retries on 429/5xx/network), `mock.rs` (tests never reach the network), `verdict.rs` (strict JSON verdict, mapped to the `code` shown on markers), `prompts.rs` (system and user text), `practice.rs`, `keystore.rs` (keys in the OS keychain via `keyring`, service `com.mate.notes`).
- `src-tauri/src/commands/`: `ai.rs` (status is `{configured, provider, model}` only; keys never cross into the frontend), `recognize.rs` (a cached provider per key and model, a per-page concurrency gate, `run_gated`, consent checked again when a queued request runs), `ask.rs`, `practice.rs`, `semantics.rs`.
- `crates/mate-core/src/semantics/`: `tfidf.rs` and `related.rs` (local similarity and page graph, edges at score 0.2 and above), `summary.rs` (text-only summaries and titles, input capped at 8 000 characters).
- `crates/mate-core/src/storage/`: `recognition.rs` (verdicts keyed by page and group, element membership, invalidation on edit), `search.rs` (FTS5 with BM25), `semantics.rs` (cached summaries, keyed by content hash).

## Import (Rust side)

- `crates/mate-core/src/import/`: `sniff` (format by content) → `parse` (format module → a neutral `ImportDocument`) → `place_document` (scales pages onto Mate sheets, one transaction per page, fingerprints for re-import). Parsing never touches storage.
- Format modules: `goodnotes.rs`, `notability.rs`, `onenote.rs` (wraps `onenote_parser`, MPL-2.0, unmodified), `freenotes.rs`, `samsung.rs`. Protobuf wire reader in `pb.rs`; `zipsrc.rs` is the only zip access point.
- Guards: zip entry count and unpacked-byte budget checked before any entry is read; duplicate and unsafe entry names rejected; LZ4 output counted against the budget and blocks rejected before allocation; plist event and size caps (Notability); `.onepkg` declared sizes and decompression work checked before unpacking. Per-file caps and the 60 s deadline are set in `ImportLimits`; nesting depth is bounded in the protobuf reader.
- `src-tauri/src/commands/import.rs` runs each file in `spawn_blocking` (one import at a time), `open_files.rs` routes opened paths. The smoke example `crates/mate-core/examples/import_smoke.rs` runs the same pipeline into an in-memory store.

## Data flow for a stroke

1. Pointer events → `createPointerAdapter` (capture, coalesced points, palm rules) → `CanvasView`.
2. Live: stabilised points + predicted tail rendered on the interaction canvas each frame.
3. Pointer-up: normalise → stabilise → (fountain pen: pressure smoothing + nib flatness) → resample (Catmull-Rom, tol 0.08) → simplify (RDP, zoom-bucketed ε) → `Element{type:"stroke"}`.
4. `editorStore.addElement` → history entry + spatial index + `elementsQueue.enqueueUpsert`.
5. `SnapshotCache.append` draws it into the static bitmap; the queue flushes to `upsert_elements` 150 ms later.
