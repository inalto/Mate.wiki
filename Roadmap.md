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
| **10 — Android and iPad** | ✅ Android done (v0.7.0) · 📝 iPad pending | Android tablets: a signed APK (API 24+, arm64) with tablet chrome, pages opened in place, saving on hide, the system file picker for `content://` files, exports through the share sheet, and a release CI job. iPad is still a study. See [[Mobile]] |
| **11 — Touch, templates, folders, presets, code** | ✅ done (v0.8.0, v0.9.0) | Finger drawing, more paper templates, nested library folders, graph presets, runnable code blocks. See [[Code]] |
| **12 — Line ends, dock, media, dictation** | ✅ done (v1.0.0) | Arrow, dot and bar line ends with a popover after snapping (`content.caps`), a toolbar that docks to any edge with the paper picker inside it (`toolbarDock`), SVG hardening and audio/video elements (`media`) with players, and dictation through OpenAI, Groq, Mistral, a local server or a custom address. See [[Media]] and [[Dictation]] |

Phases 1 to 5 are done and shipped. Phases 6 to 9 are done in v0.6.0; phase 10 is done for Android in v0.7.0 and iPad is still a study (see [[Mobile]]). Version 0.8.0 and 0.9.0 added touch, templates, folders, presets and runnable code, and **v1.0.0 shipped line ends, the dockable toolbar, media and dictation**. The checks below need real hardware, real files or a signed release, and cannot be done in CI.

## Next: real-device and release verification

- **Dock positions (by eye):** on a real window and on an Android tablet, dock the toolbar at the top, bottom, left and right. Check that the page area sits beside the bar and ink is never covered, that the bar scrolls when it does not fit (mouse wheel sideways at top and bottom), that the paper picker, presets, eraser, shape and line-ends popovers open away from the edge and stay inside the window, and that left and right are not offered on a phone.
- **Media playback through the asset protocol:** insert an mp3, an m4a, a wav, an ogg, an mp4 and a webm file on each platform and play them; check seeking, volume, the 10 px selection strip at the top of a player, letterboxing of a video that is not 16:9, that the placeholder appears in PNG, SVG and PDF exports, and that a `.mate` export imported on another machine still plays. Check the `media-src` policy in a release build, not only in `tauri dev`.
- **Microphone prompts per platform:** Windows (WebView2 prompt and the Settings toggle), macOS (the prompt text, and whether a signed hardened build needs `com.apple.security.device.audio-input` in its entitlements), Linux (WebKitGTK grants or refuses; note what happens), Android (the runtime permission and the denied path: the toast, never a hang). iPad is not built.
- **Speech provider calls:** with a real key for OpenAI, Groq and Mistral, dictate a sentence in English and one in another language and check the text; test a local Whisper-style server on `http://127.0.0.1:8000/v1`; check that a wrong key, a wrong model name and an unreachable address each give a readable toast; check that "Not now" asks again the next time and that nothing is sent without consent.
- **Haptic pen (Windows):** draw with a haptic pen (for example a Surface Slim Pen 2): a buzz while inking, a click when a shape snaps, no buzz with the setting off, and the buzz stops when the pen leaves the canvas. The pointer-to-pen mapping is unverified; if there is no buzz at all, see `src-tauri/src/commands/haptics.rs`.
- **Real notebook files:** import real exports from GoodNotes, Notability, OneNote, Freenotes and Samsung Notes (keep them in the gitignored `docs/import-samples/`), and check the report against what the app shows.
- **Signed release:** generate the signing key, paste the public key into `src-tauri/updater.pub` and `tauri.conf.json`, add the `TAURI_SIGNING_PRIVATE_KEY` secret, tag a release, then check that `latest.json` is uploaded and that an update installs on Windows (restarts by itself), macOS and Linux ("Restart to update").
- **Multi-window:** open a page in its own window and draw; rename the page and watch the window title; trash the page and check its window closes; close the main window with page windows open and check the order (page windows flush first); force a save failure and check the close is stopped. In a production build (not only `tauri dev`), check that a page window loads `/edit/<id>?window=1` and shows the page; change the theme, a shortcut and a pen colour in different windows and check every window follows and nothing is reverted.
- **Shortcuts and settings:** rebind a shortcut, reset it, and check that collisions are refused; check the search box on each section; make a backup, unzip it and import each `.mate` file into a fresh library, and check the pages match. Reset local data is destructive, so only test it on a throwaway profile.

## Next

- **Google Drive, Dropbox and OneDrive sharing** through their APIs (upload and link from inside Mate). Each needs an OAuth client that the project registers and owns.
- **OS share sheets** (Windows Share, macOS Share menu).
- **SymPy** in Pyodide for integrals and differential equations, as an opt-in download of about 30 to 40 MB.
- **iPad build**, and on Android: display names for picked files, opening `.mate` from the Files app and "Share to Mate", keys in the Android Keystore, testing on real pen tablets. See [[Mobile]].
- **Native-speaker review** of the machine-translated languages (Spanish, French, German, Portuguese, Japanese, Chinese). See [[Languages]].

Also studied and deferred: GeoGebra and Desmos embeds (licence terms), Mathpix and MyScript (paid recognition), Maxima and `wolframscript` (user-installed backends).

## Principles that won't change

- Local-first; the network is never a gate. Any future sync is opt-in and self-hostable.
- AI features are off until the user sets up a provider and gives permission, and always pluggable. A local model keeps everything on the machine.
- Network features (sharing, Wolfram|Alpha) are opt-in, use the user's own account or key, and keep secrets in the OS keychain.
- Ink stays ink: recognition annotates, it never replaces handwriting.
