# Roadmap

Each phase ships working, tested software on its own.

| Phase | Status | Delivers |
|---|---|---|
| **1 — Foundation and ink editor** | ✅ done | Repo scaffold, Rust core + SQLite storage, Tauri IPC, app shell (home / library / trash / settings) with four themes, ink canvas (pen, highlighter, fountain pen), eraser, lasso, undo/redo, tabs & split view, sidebar, thumbnails, PNG/SVG export, `.mate` archive round-trip, safe close + recovery, CI matrix |
| **2 — Rich content** | ✅ done (v0.2.0) | Text boxes (rich text), images, shapes with ink-to-shape and scribble-to-erase, tables, code blocks, typed math (MathLive/KaTeX), 2D graph plotter, PDF import/render and PDF export with vector ink and a searchable text layer, LaTeX export |
| **3 — AI tutor (optional, bring your own key)** | ✅ done | `Provider` trait in Rust with Anthropic and OpenAI providers (cached per key and model, keys in the OS keychain); local stroke segmentation and group settling; stroke-group image capture; recognition + correctness verdict with hint → explanation → next-steps reveal; on-ink squiggle/tick/ring/unchecked markers; "couldn't check" retry; full-text search (SQLite FTS5); summaries and titles; related pages and a graph view; practice question generation |
| **4 — Importers** | ✅ done | GoodNotes, Notability, OneNote (`.one`/`.onepkg`), Freenotes, Samsung Notes (best effort) — all parsed in Rust, with an import dialog, file associations and a report of what was skipped. See [[Importing]] |
| **5 — Polish** | ✅ done (v0.5.0) | Full settings pane with search and backup/reset, rebindable shortcuts with a help overlay, palette quick actions and recent pages, multi-window page windows, welcome flow and Playground, What's new, signed in-app updater, Windows pen haptics (setting; hardware not yet verified), and the deferred-findings sweep (modal guard, menu dismissal, recovery pruning, toast expiry, clearer import limits) |

All five phases are done. The next work is maintenance, plus the checks below that need real hardware, real files or a signed release. None of them can be done in CI.

## Next: real-device and release verification

- **Haptic pen (Windows):** draw with a haptic pen (for example a Surface Slim Pen 2): a buzz while inking, a click when a shape snaps, no buzz with the setting off, and the buzz stops when the pen leaves the canvas. The pointer-to-pen mapping is unverified; if there is no buzz at all, see `src-tauri/src/commands/haptics.rs`.
- **Real notebook files:** import real exports from GoodNotes, Notability, OneNote, Freenotes and Samsung Notes (keep them in the gitignored `docs/import-samples/`), and check the report against what the app shows.
- **Signed release:** generate the signing key, paste the public key into `src-tauri/updater.pub` and `tauri.conf.json`, add the `TAURI_SIGNING_PRIVATE_KEY` secret, tag a release, then check that `latest.json` is uploaded and that an update installs on Windows (restarts by itself), macOS and Linux ("Restart to update").
- **Multi-window:** open a page in its own window and draw; rename the page and watch the window title; trash the page and check its window closes; close the main window with page windows open and check the order (page windows flush first); force a save failure and check the close is stopped. In a production build (not only `tauri dev`), check that a page window loads `/edit/<id>?window=1` and shows the page; change the theme, a shortcut and a pen colour in different windows and check every window follows and nothing is reverted.
- **Shortcuts and settings:** rebind a shortcut, reset it, and check that collisions are refused; check the search box on each section; make a backup, unzip it and import each `.mate` file into a fresh library, and check the pages match. Reset local data is destructive, so only test it on a throwaway profile.

## Principles that won't change

- Local-first; the network is never a gate. Any future sync is opt-in and self-hostable.
- AI features are off until the user adds a key, and always pluggable.
- Ink stays ink: recognition annotates, it never replaces handwriting.
