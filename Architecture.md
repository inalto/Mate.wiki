# Architecture

```
┌──────────────────────────── desktop window (Tauri 2) ────────────────────────────┐
│  WebView (React 19 + TypeScript, Vite)                                           │
│   routes/  Home · Library · Trash · Settings · Welcome · Editor                   │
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

- **Local-first.** Every write goes to SQLite on this machine first. The network paths are all optional: the AI tutor (Phase 3 and 6), which makes no call until the user gives consent and sets up a provider; sharing to Nextcloud (Phase 8), which uploads only when asked; Wolfram|Alpha (Phase 9), which is asked only on demand; and the update check against GitHub Releases, which can be turned off in Settings. The schema keeps `created_at`, `updated_at`, `deleted_at`, `version` and `last_write_id` on every row so a sync layer can be added later without a migration.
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
| `lifecycle/` | Safe-close handshake with Rust and the restart-recovery card. `close.ts` (per-window close), `crossWindow.ts` (reacts to `notebook://changed` from other windows), `flushOnly.ts` (flush on request before an update installs). |
| `routes/Settings/` | The settings pane: `nav.ts` (groups and sections), `search.ts` (index and fuzzy search), `rows.tsx` (the row kit: toggle, select, slider, colour, button rows), `sections/*` (one file per section). `pendingWiring.ts` lists keys not yet wired to the editor; it is empty. |
| `keys/` | Shortcuts: `actions.ts` (the action set, labels, groups and default keys), `keybindings.ts` (combo parsing, overrides, collisions, reserved keys), `shortcuts.ts` and `editorCommands.ts` (dispatch, guarded by the modal depth), `useKeyMap.ts` (the live map for hints and the palette), `KeybindingsSection.tsx` and `ShortcutHelp.tsx`. `windowBridge.ts` opens a page in its own window. |
| `onboarding/` | Launch checks (`LaunchChecks.tsx`, `launch.ts`): first-run redirect to `/welcome`, file launches that skip it, the Playground page (`playground.ts`). |
| `whatsnew/` | Bundled release notes, `<version>.md`, shown once after an update (`WhatsNew.tsx` in components). |
| `connectors/` | Pure connector logic: `anchors.ts` (side anchors on rotated bounds and shape outlines), `route.ts` (straight, curve and elbow routing, label position), `geometry.ts` (route, bounds, hit, caps, label pill; kept separate so the spatial index can import it), `index.ts` (`routeConnector` resolves bound ends). The store keeps a `bindings` index and the reroute hook inside `commit`: connectors bound to any changed element are rerouted and their rows join the same history entry and write batch; deleting a bound element frees that end. |
| `frames/` | `contain.ts` (`frameOf`: smallest frame holding an element's centre; frame children move with the frame), frame order, presets. The presentation state in the editor store, `canvas/presentCamera.ts` and `PresentationBar` build on it. |
| `mindmap/` | Pure tree ops (`tree.ts`), layout (`layout.ts`), styles and branch palette (`styles.ts`), FreeMind and OPML import (`import.ts`), the memoised view (`cache.ts`), hit testing, and `editSession.ts` for topic editing. The overlay (`overlay/MindmapOverlay.tsx`, `MindNodeEditor.tsx`) draws focus, plus buttons, toggles and the drag re-parent. |
| `tools/smartGuides.ts`, `text/wrap.ts` | Smart-guide snapping and equal spacing; greedy word wrap shared by shape text on canvas, SVG and PDF. |
| `components/ai/` | The AI setup UI shared by Settings and the welcome flow: `AiSetup` (loads the catalog and status), `NeedsExplainer` (what Mate needs from an AI), `ProviderPicker` (cards in three groups), `ConnectionFields` (model, address, key, test, permission). The provider list comes from Rust over IPC; the UI keeps no copy. |
| `math/` | `cas.ts` (pure, offline: Compute operations, `localCheck`, plain-text converter, on its own Compute Engine instance), `computeResult.ts` (inserting a result box as one undo step), `useWolframItem.ts` (the Ask Wolfram\|Alpha menu item). `components/ComputeMenu.tsx` is the menu in the selection bar. |
| `i18n/`, `locales/` | `i18n/index.ts` starts i18next (English built in, other languages loaded on demand), `i18n/language.ts` holds the language list and resolves `system` to a language and applies it (also to MathLive). `locales/<code>/translation.json` are the catalogues. Components call `t()`. See [[Languages]]. |
| `media/` | `insert.ts` (extensions, file dialog, drop and paste, size check), `MediaLayer.tsx` (an always-mounted overlay per pane with one `<audio controls>` or `<video controls>` per `media` element, placed from the camera; pointer events pass to the canvas unless the cursor tool is active, and a 10 px top strip selects the player), `element.ts`, `url.ts` (asset id to protocol URL). `renderers/media.ts` draws the placeholder for canvas, SVG, PDF and thumbnails. See [[Media]]. |
| `speech/` | `recorder.ts` (`MediaRecorder` wrapper: mime choice, 5-minute cap), `dictate.ts` (consent check, record, transcribe through `ipc/speech.ts`, insert a text box or append to the focused one). `components/DictateButton.tsx` is the toolbar button and `components/speech/SpeechSetup.tsx` the settings UI. See [[Dictation]]. |
| `components/Toolbar.tsx`, `DockPopover.tsx` | The toolbar is a dock bar: `data-dock` follows `toolbarDock` (top, bottom, left, right; mobile allows top and bottom only), the editor lays the bar and the canvas pane out as flex siblings so ink is never covered, and the bar scrolls along its axis. `DockPopover` renders toolbar popovers (paper picker, presets, eraser, shapes) in a portal on `<body>` so the scrolling bar cannot clip them, and places them away from the docked edge inside the window. |
| `ipc/windows.ts`, `ipc/updater.ts`, `ipc/backup.ts`, `ipc/haptics.ts` | Typed wrappers for page windows, the updater (`UpdateSection.tsx` in components), backup and reset, and pen haptics. |

## Rust side

- **Commands** are thin: lock `AppState.storage`, call into `mate-core`, map errors to `String`. Long operations (dialogs, archive import, file writes) run in `spawn_blocking`.
- **`CloseGate`** (`commands/lifecycle.rs`) is a pure state machine for the close handshake: on `CloseRequested` the window is held, JS is asked to flush, an 8 s watchdog cancels, and the gate *fails open* if the frontend never acknowledges (so a dead webview can still be closed).
- **Storage** (`crates/mate-core/src/storage/`): ordered migrations `schema.sql` (v1) and `schema_v2.sql` (tutor tables) tracked in a `schema_version` table; WAL for file-backed databases; soft delete cascades by a shared timestamp so `restore` brings back exactly what was trashed together; limits (5000 elements/page, 50 000 points/stroke) are validated before any write.

## Windows, updater and haptics (Rust side)

- **Page windows** (`src-tauri/src/windows.rs`, `commands/windows.rs`): `PageWindows` keeps one window per page id (labels `page-<id>`, URL `/edit/<id>?window=1`). The registry is pure over two host traits, so it is unit-tested with fakes. Each window has its own `CloseGate`; a main close waits for every page window's flush first. `notebook://changed` is emitted by each mutating notebook command, after the mutation succeeds, to every window.
- **Settings** (`crates/mate-core/src/settings.rs`): `Settings::load` is lenient: a wrong-typed field falls back to its default and the rest of the file is kept. A fixture (`crates/mate-core/tests/fixtures/settings-defaults.json`, generated from the TypeScript defaults) keeps the Rust and TypeScript defaults equal.
- **Backup and reset** (`mate-core` `archive::export_backup`, `wipe_local_data`; `commands/archive.rs`): the backup is a zip of each book plus `backup.json`, built under the storage lock and zipped outside it. Reset writes a recovery zip first, swaps in an in-memory database so the file can be deleted on Windows, wipes local files and restarts. A failed wipe leaves a `reset-incomplete` marker that the UI shows on the next start.
- **Updater** (`commands/updater.rs`): `tauri-plugin-updater` against the GitHub release manifest, signature checked by the plugin. `install_update` asks every window to flush (`FlushCoordinator`, pure over a `FlushHost` trait) and aborts if one reports a failure or does not answer within 10 s. The placeholder public key is detected and reported as "not configured".
- **Pen haptics** (`commands/haptics.rs`): `pen_haptics_pulse` only enqueues; one worker thread (bounded queue of 256) drives the Windows haptics API. Off Windows it does nothing. Pointer ids are mapped with a bounded scan and a negative cache.
- **Prune** (`commands/lifecycle.rs`): on start, only the 10 newest recovery zips and the 10 newest recovery JSON files are kept.

## AI tutor (Rust side)

- `crates/mate-core/src/ai/`: `catalog.rs` (the static table of providers: id, label, wire format, address, paths, default model, key needs, vision, structured-output mode, token parameter, headers, key URL, cost and privacy lines; `list_ai_providers` serves it to the UI), `provider.rs` (the `Provider` trait, `AiError`), `anthropic.rs` and `openai.rs` (HTTP, 30 s timeout, 120 s for local providers, retries on 429/5xx/network; `openai.rs` serves every OpenAI-compatible service through per-provider `Quirks` and also lists models), `mock.rs` (tests never reach the network), `verdict.rs` (strict JSON verdict, mapped to the `code` shown on markers), `prompts.rs` (system and user text), `practice.rs`, `keystore.rs` (keys in the OS keychain via `keyring`, service `com.mate.notes`).
- `src-tauri/src/commands/`: `ai.rs` (status has no key field; keys never cross into the frontend), `recognize.rs` (a cached provider per key and model, a per-page concurrency gate, `run_gated`, consent checked again when a queued request runs), `ask.rs`, `practice.rs`, `semantics.rs`. `ai.rs` also lists the catalog, fetches models and tests a connection; its status is `{configured, provider, model, consent, needsKey, vision, baseUrl}`, still without any key.
- `crates/mate-core/src/semantics/`: `tfidf.rs` and `related.rs` (local similarity and page graph, edges at score 0.2 and above), `summary.rs` (text-only summaries and titles, input capped at 8 000 characters).
- `crates/mate-core/src/storage/`: `recognition.rs` (verdicts keyed by page and group, element membership, invalidation on edit), `search.rs` (FTS5 with BM25), `semantics.rs` (cached summaries, keyed by content hash).

## Dictation (Rust side)

- `crates/mate-core/src/ai/speech.rs`: the speech catalog (`openai`, `groq`, `mistral`, `local`, `custom`: default model, default address, key needs, key URL, whether the address is editable), the address rule shared with the tutor (`https://`, or `http://` on a local host), and `transcribe`, which posts a multipart form (`file`, `model`, optional `language`) to `{address}/audio/transcriptions` with reqwest and reads `{ "text": ... }`. Tests never reach the network.
- `src-tauri/src/commands/speech.rs`: `list_speech_providers`, `get_speech_status`, `set_speech_key`, `clear_speech_key` and `transcribe_audio`. Keys are in the keychain (account `speech:<id>`) and never come back over IPC. `transcribe_audio` receives the recording as the raw request body with `x-speech-mime` and `x-speech-language` headers, checks consent and set-up again, refuses more than 25 MiB and runs in `spawn_blocking`.
- `src-tauri/Info.plist` has the microphone usage string; the Android manifest has `RECORD_AUDIO`.

## Sharing (Rust side)

- `crates/mate-core/src/share/folders.rs`: finds the folders Dropbox, Google Drive, OneDrive, iCloud Drive and the Nextcloud client sync. Pure over an injected `Env` (variables, home, file reads, directory lists, volumes), so every rule is unit-tested with fakes.
- `crates/mate-core/src/share/nextcloud.rs`: Login Flow v2, WebDAV `MKCOL` and `PUT`, OCS public link, revoke. Blocking `reqwest`, tested against a mock server. `share/mod.rs` has the safe file name and numbered name rules.
- `src-tauri/src/commands/share.rs`: `detect_sync_folders`, `save_archive_to`, `pick_folder`, `nextcloud_login_start`, `nextcloud_login_poll`, `nextcloud_status`, `nextcloud_logout`, `nextcloud_share`. The app password lives in the keychain (account `nextcloud`) and never crosses IPC. See [[Sharing]].
- `commands/open_files.rs` routes opened `.mate` files to the import dialog, like the other notebook formats.

## Maths engines (Rust side)

- `crates/mate-core/src/math/wolfram.rs`: the Short Answers request. The AppID is kept out of logs and error messages.
- `src-tauri/src/commands/math.rs`: `set_wolfram_appid`, `clear_wolfram_appid`, `wolfram_status`, `test_wolfram_appid`, `wolfram_short_answer`. The AppID is in the keychain (account `wolframalpha`). The answer command refuses unless `wolframConsent` is on. The offline engine is entirely in the frontend (`math/cas.ts`). See [[Maths Engines]].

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
