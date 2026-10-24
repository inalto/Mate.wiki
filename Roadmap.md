# Roadmap

Each phase ships working, tested software on its own.

| Phase | Status | Delivers |
|---|---|---|
| **1 — Foundation and ink editor** | ✅ done | Repo scaffold, Rust core + SQLite storage, Tauri IPC, app shell (home / library / trash / settings) with four themes, ink canvas (pen, highlighter, fountain pen), eraser, lasso, undo/redo, tabs & split view, sidebar, thumbnails, PNG/SVG export, `.mate` archive round-trip, safe close + recovery, CI matrix |
| **2 — Rich content** | ✅ done (v0.2.0) | Text boxes (rich text), images, shapes with ink-to-shape and scribble-to-erase, tables, code blocks, typed math (MathLive/KaTeX), 2D graph plotter, PDF import/render and PDF export with vector ink and a searchable text layer, LaTeX export |
| **3 — AI tutor (optional, bring your own key)** | ✅ done | `Provider` trait in Rust with Anthropic and OpenAI providers (cached per key and model, keys in the OS keychain); local stroke segmentation and group settling; stroke-group image capture; recognition + correctness verdict with hint → explanation → next-steps reveal; on-ink squiggle/tick/ring/unchecked markers; "couldn't check" retry; full-text search (SQLite FTS5); summaries and titles; related pages and a graph view; practice question generation |
| **4 — Importers** | ✅ done | GoodNotes, Notability, OneNote (`.one`/`.onepkg`), Freenotes, Samsung Notes (best effort) — all parsed in Rust, with an import dialog, file associations and a report of what was skipped. See [[Importing]] |
| **5 — Polish** | ✅ done (v0.5.0) | Full settings pane with search and backup/reset, rebindable shortcuts with a help overlay, palette quick actions and recent pages, multi-window page windows, welcome flow and Playground, What's new, signed in-app updater, Windows pen haptics (setting; hardware not yet verified), and the deferred-findings sweep (modal guard, menu dismissal, recovery pruning, toast expiry, clearer import limits) |
| **6 — AI providers** | ✅ done (v0.6.0) | A provider catalog in Rust (`ai/catalog.rs`): Anthropic, OpenAI, OpenRouter, Google Gemini, Groq, Mistral, DeepSeek, Z.ai, Moonshot Kimi, xAI Grok and Together; Ollama and LM Studio on this computer; any OpenAI-compatible server. Per-provider quirks (structured-output mode, token parameter, headers), model listing, a connection test, an explainer of what Mate needs from an AI, and a text-only note that turns checking off. See [[AI Providers]] |
| **7 — Multilingual interface** | ✅ done (v0.6.0) | i18next with JSON catalogues under `src/locales/`, a Language setting (System by default), English and Italian reviewed, Spanish, French, German, Portuguese (Brazil), Japanese and Chinese (Simplified) as machine-translated first passes, a catalogue test. See [[Languages]] |
| **8 — Sharing** | ✅ done (v0.6.0) | A Share dialog: save a `.mate` copy into a detected Dropbox, Google Drive, OneDrive, iCloud Drive or Nextcloud folder, or upload to Nextcloud (Login Flow v2, WebDAV) and copy a public link with an optional expiry; `.mate` registered as a file type. See [[Sharing]] |
| **9 — Maths engines** | ✅ done (v0.6.0) | A Compute menu (evaluate, simplify, expand, solve, numeric value) on the bundled Compute Engine, "Check locally" for the tutor's equations, and optional Wolfram\|Alpha with your own AppID. See [[Maths Engines]] |
| **10 — Android and iPad** | 📝 study | A feasibility study, no build yet. Conclusion: Tauri 2 mobile, about 4 to 6 person-weeks. See [[Mobile]] |

Phases 1 to 5 are done and shipped. Phases 6 to 9 are done in v0.6.0; phase 10 is a study (see [[Mobile]]). The checks below need real hardware, real files or a signed release, and cannot be done in CI.

## Next: real-device and release verification

- **Haptic pen (Windows):** draw with a haptic pen (for example a Surface Slim Pen 2): a buzz while inking, a click when a shape snaps, no buzz with the setting off, and the buzz stops when the pen leaves the canvas. The pointer-to-pen mapping is unverified; if there is no buzz at all, see `src-tauri/src/commands/haptics.rs`.
- **Real notebook files:** import real exports from GoodNotes, Notability, OneNote, Freenotes and Samsung Notes (keep them in the gitignored `docs/import-samples/`), and check the report against what the app shows.
- **Signed release:** generate the signing key, paste the public key into `src-tauri/updater.pub` and `tauri.conf.json`, add the `TAURI_SIGNING_PRIVATE_KEY` secret, tag a release, then check that `latest.json` is uploaded and that an update installs on Windows (restarts by itself), macOS and Linux ("Restart to update").
- **Multi-window:** open a page in its own window and draw; rename the page and watch the window title; trash the page and check its window closes; close the main window with page windows open and check the order (page windows flush first); force a save failure and check the close is stopped. In a production build (not only `tauri dev`), check that a page window loads `/edit/<id>?window=1` and shows the page; change the theme, a shortcut and a pen colour in different windows and check every window follows and nothing is reverted.
- **Shortcuts and settings:** rebind a shortcut, reset it, and check that collisions are refused; check the search box on each section; make a backup, unzip it and import each `.mate` file into a fresh library, and check the pages match. Reset local data is destructive, so only test it on a throwaway profile.

## Next

- **Google Drive, Dropbox and OneDrive sharing** through their APIs (upload and link from inside Mate). Each needs an OAuth client that the project registers and owns.
- **OS share sheets** (Windows Share, macOS Share menu).
- **SymPy** in Pyodide for integrals and differential equations, as an opt-in download of about 30 to 40 MB.
- **A mobile build** for Android tablets first, then iPad. See [[Mobile]].
- **Native-speaker review** of the machine-translated languages (Spanish, French, German, Portuguese, Japanese, Chinese). See [[Languages]].

Also studied and deferred: GeoGebra and Desmos embeds (licence terms), Mathpix and MyScript (paid recognition), Maxima and `wolframscript` (user-installed backends).

## Principles that won't change

- Local-first; the network is never a gate. Any future sync is opt-in and self-hostable.
- AI features are off until the user sets up a provider and gives permission, and always pluggable. A local model keeps everything on the machine.
- Network features (sharing, Wolfram|Alpha) are opt-in, use the user's own account or key, and keep secrets in the OS keychain.
- Ink stays ink: recognition annotates, it never replaces handwriting.
