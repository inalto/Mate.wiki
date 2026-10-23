# Roadmap

Each phase ships working, tested software on its own.

| Phase | Status | Delivers |
|---|---|---|
| **1 — Foundation and ink editor** | ✅ done | Repo scaffold, Rust core + SQLite storage, Tauri IPC, app shell (home / library / trash / settings) with four themes, ink canvas (pen, highlighter, fountain pen), eraser, lasso, undo/redo, tabs & split view, sidebar, thumbnails, PNG/SVG export, `.mate` archive round-trip, safe close + recovery, CI matrix |
| **2 — Rich content** | ✅ done (v0.2.0) | Text boxes (rich text), images, shapes with ink-to-shape and scribble-to-erase, tables, code blocks, typed math (MathLive/KaTeX), 2D graph plotter, PDF import/render and PDF export with vector ink and a searchable text layer, LaTeX export |
| **3 — AI tutor (optional, bring your own key)** | ✅ done | `Provider` trait in Rust with Anthropic and OpenAI providers (cached per key and model, keys in the OS keychain); local stroke segmentation and group settling; stroke-group image capture; recognition + correctness verdict with hint → explanation → next-steps reveal; on-ink squiggle/tick/ring/unchecked markers; "couldn't check" retry; full-text search (SQLite FTS5); summaries and titles; related pages and a graph view; practice question generation |
| **4 — Importers** | ✅ done | GoodNotes, Notability, OneNote (`.one`/`.onepkg`), Freenotes, Samsung Notes (best effort) — all parsed in Rust, with an import dialog, file associations and a report of what was skipped. See [[Importing]] |
| **5 — Polish** | next | Full settings pane, rebindable shortcuts, onboarding playground, multi-window, auto-updater, Windows inking haptics, What's new |

## Principles that won't change

- Local-first; the network is never a gate. Any future sync is opt-in and self-hostable.
- AI features are off until the user adds a key, and always pluggable.
- Ink stays ink: recognition annotates, it never replaces handwriting.
