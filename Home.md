# Mate

**Mate** is a local-first handwriting and math notes app for the desktop — Windows, macOS and Linux. Write with a pen on an endless canvas or on paged sheets, organise pages into books, sections and shelves, and keep everything on your own machine in a single SQLite file. No account, no cloud, no subscription.

It is built with **Tauri 2** (Rust shell + core crate) and a **React 19 / TypeScript** frontend. The ink pipeline is tuned for low-latency pen input: pressure, tilt, palm rejection, stroke stabilisation and a snapshot-cached Canvas2D renderer.

## Status

All five phases are complete. Phase 2 shipped as v0.2.0; Phase 3 adds the optional AI tutor; Phase 4 adds importers for GoodNotes, Notability, OneNote, Freenotes and Samsung Notes (see [[Importing]]); Phase 5 ships as v0.5.0 with the polish listed below:

- Books → sections → pages (nestable) with shelves, favourites, trash with retention
- Pen, highlighter and fountain pen with presets, palettes and recent colours
- Infinite canvas and paper mode (A4, Letter, 16:9, 4:3, square; ruled/grid/dot/blank)
- Eraser (whole / partial), lasso select, move, scale, arrange, undo/redo
- Tabs, split view, sidebar (tree or split layout, left- or right-handed)
- PNG and SVG export, `.mate` archive export/import
- Safe close: pending ink is flushed before the window closes; a recovery file is written if it can't be
- Four themes: light, dark, sepia, high-contrast
- Shapes (drawn or recognised from ink), scribble-to-erase
- Rich text boxes, tables, code blocks, typed math (MathLive/KaTeX), 2D graphs
- Images and PDF import (annotate on top of any PDF), PDF and LaTeX export
- Insert-space tool, align/distribute, `.mate` archives carry images and PDFs

- Optional AI tutor, off by default: handwritten maths checked by Anthropic or OpenAI with your own key, hints and explanations, ask about a line, search, summaries, related pages, a graph and practice questions
- Settings pane with search and every option (see [[Settings]]), rebindable keyboard shortcuts and a `?` help overlay (see [[Shortcuts]]), Ctrl+K for search and quick actions
- Pages open in their own window (Ctrl+Shift+N), with safe close across windows
- Welcome flow with a Playground page, and a What's new notice after updates
- In-app updates from GitHub Releases, signed with minisign (see [[Updates]])
- Windows pen haptics (a setting; not yet verified on haptic pen hardware)
- Backup of every book in one zip, and a reset that writes a recovery zip first

Next: maintenance and real-device verification. See [[Roadmap]].

Source: https://github.com/inalto/Mate

## Pages

- [[AI Tutor]] — setup, providers, privacy, the Tutor settings, how checking works
- [[Settings]] — every settings section and key, with defaults
- [[Shortcuts]] — default shortcuts and the rules for rebinding them
- [[Architecture]] — crates, processes, IPC, rendering layers
- [[Data Model]] — books, sections, pages, elements, settings, storage
- [[Importing]] — supported formats, what is and is not imported, limits, re-importing
- [[Ink Engine]] — input pipeline, stabiliser, stroke geometry, rendering
- [[Building and Testing]] — prerequisites, dev loop, tests, release builds, CI
- [[Updates]] — signing keys, release manifest, how in-app updates work
- [[Roadmap]] — phases and what each delivers
- [[Contributing]] — conventions, review process, where things live
