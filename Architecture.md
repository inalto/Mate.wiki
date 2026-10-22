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

- **Local-first.** Every write goes to SQLite on this machine first. There is no network path in Phase 1. The schema keeps `created_at`, `updated_at`, `deleted_at`, `version` and `last_write_id` on every row so a sync layer can be added later without a migration.
- **The frontend never touches disk.** All persistence goes through `src/ipc/*.ts` wrappers over Tauri commands. SQLite, settings, thumbnails, exports and recovery files are written by Rust.
- **Core is testable without a window.** `mate-core` has no Tauri dependency; its storage, model, settings and archive code is unit-tested with `cargo test`.
- **Pen first.** The canvas uses pointer capture, coalesced and predicted events, a static snapshot bitmap plus a live interaction layer, so a stroke is drawn on the frame it arrives.

## Frontend layers

| Layer | Responsibility |
|---|---|
| `routes/` | Screens. `Editor` mounts one or two `CanvasView` panes (split view) and the chrome. |
| `components/` | Shell, sidebar, tabs, top bar, toolbar, preset menu, selection bar, dialogs, toast. |
| `stores/` | zustand stores. `notebook` (tree + trash), `settings`, `tabs`, `editor` (one instance per pane via `createEditorStore()`; `useFocusedEditor()` targets the focused pane). |
| `canvas/` | Camera math, background pattern generation, pointer adapter (palm rejection, pen buttons, pinch), `SnapshotCache`, gesture handling, stroke commit pipeline, tool interactions. |
| `ink/` | Pure geometry: point normalisation, stabiliser, pen parameters, capsule runs, resampling, theme ink colour map, `renderStroke`. No React. |
| `tools/` | Pure editing logic: eraser (whole/partial), lasso, history (undo/redo), spatial index, z-order. |
| `ipc/` | One async wrapper per Tauri command, plus `elementsQueue` — a coalescing write-behind queue (150 ms debounce, 200-item cap, deletes before upserts, per-page retry, `flushAll()` for close). |
| `export/` | `scene.ts` (shared drawing of background + elements for a region), `renderToCanvas`, `renderToSvg`, `exportPage`. Thumbnails reuse `scene.ts`. |
| `lifecycle/` | Safe-close handshake with Rust and the restart-recovery card. |

## Rust side

- **Commands** are thin: lock `AppState.storage`, call into `mate-core`, map errors to `String`. Long operations (dialogs, archive import, file writes) run in `spawn_blocking`.
- **`CloseGate`** (`commands/lifecycle.rs`) is a pure state machine for the close handshake: on `CloseRequested` the window is held, JS is asked to flush, an 8 s watchdog cancels, and the gate *fails open* if the frontend never acknowledges (so a dead webview can still be closed).
- **Storage** (`crates/mate-core/src/storage/`): `schema.sql` applied at v1 via a `schema_version` table; WAL for file-backed databases; soft delete cascades by a shared timestamp so `restore` brings back exactly what was trashed together; limits (5000 elements/page, 50 000 points/stroke) are validated before any write.

## Data flow for a stroke

1. Pointer events → `createPointerAdapter` (capture, coalesced points, palm rules) → `CanvasView`.
2. Live: stabilised points + predicted tail rendered on the interaction canvas each frame.
3. Pointer-up: normalise → stabilise → (fountain pen: pressure smoothing + nib flatness) → resample (Catmull-Rom, tol 0.08) → simplify (RDP, zoom-bucketed ε) → `Element{type:"stroke"}`.
4. `editorStore.addElement` → history entry + spatial index + `elementsQueue.enqueueUpsert`.
5. `SnapshotCache.append` draws it into the static bitmap; the queue flushes to `upsert_elements` 150 ms later.
