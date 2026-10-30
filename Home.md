# Mate

**Mate** is a local-first handwriting and math notes app for the desktop — Windows, macOS and Linux. Write with a pen on an endless canvas or on paged sheets, organise pages into books, sections and shelves, and keep everything on your own machine in a single SQLite file. No account, no cloud, no subscription.

It is built with **Tauri 2** (Rust shell + core crate) and a **React 19 / TypeScript** frontend. The ink pipeline is tuned for low-latency pen input: pressure, tilt, palm rejection, stroke stabilisation and a snapshot-cached Canvas2D renderer.

## Status

Version **1.2.0** is the current release (see below). Version **0.6.0** was the expansion release. Phases 1 to 5 shipped the app (v0.5.0 was the polish release). Phases 6, 8 and 9 add more AI providers, sharing and maths engines. Phase 7, the multilingual interface, is in progress. Phase 10, Android and iPad, is a feasibility study only (see [[Mobile]]). New in 0.6.0:

- **More AI providers.** Eleven cloud services, Ollama and LM Studio on your own computer, and any OpenAI-compatible server. See [[AI Providers]].
- **Sharing.** Save a `.mate` copy into Dropbox, Google Drive, OneDrive, iCloud Drive or Nextcloud folders, or upload to Nextcloud and get a link. `.mate` files open with a double-click. See [[Sharing]].
- **Maths engines.** A Compute menu (evaluate, simplify, expand, solve, numeric value) that works offline, a local second opinion on the tutor, and optional Wolfram|Alpha. See [[Maths Engines]].
- **Languages.** English and Italian are complete; Spanish, French, German, Portuguese (Brazil), Japanese and Chinese (Simplified) are machine-translated first passes. See [[Languages]].
- The new logo.

The earlier phases delivered:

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

- Optional AI tutor, off by default: handwritten maths checked by the AI provider of your choice with your own key (or by a local model), hints and explanations, ask about a line, search, summaries, related pages, a graph and practice questions
- Settings pane with search and every option (see [[Settings]]), rebindable keyboard shortcuts and a `?` help overlay (see [[Shortcuts]]), Ctrl+K for search and quick actions
- Pages open in their own window (Ctrl+Shift+N), with safe close across windows
- Welcome flow with a Playground page, and a What's new notice after updates
- In-app updates from GitHub Releases, signed with minisign (see [[Updates]])
- Windows pen haptics (a setting; not yet verified on haptic pen hardware)
- Backup of every book in one zip, and a reset that writes a recovery zip first

Version **0.9.0** adds nested library folders, graph presets per graph kind and running JavaScript, TypeScript and Python in code blocks (see [[Code]]).

Version **1.0.0** adds:

- **Line ends.** An arrow, dot or bar at either end of a straightened line or arrow, from a small panel after the snap or from the selection bar. See [[Ink Engine]].
- **A dockable toolbar.** Top, bottom, left or right, with the paper picker inside it. See [[Settings]].
- **Media.** SVG images, and audio and video players on the page. See [[Media]].
- **Dictation.** Record your voice and get text, through OpenAI, Groq, Mistral or a speech server of your own, only after you allow it. See [[Dictation]].

Version **1.1.0** adds:

- **Dictated maths.** Say an equation and get an equation box, in English, Italian, French, Spanish, German and Portuguese; an optional AI tidy-up. See [[Dictation]].
- **Two-way lasso.** An anticlockwise loop selects everything it touches. See [[Ink Engine]].
- **Swipe to turn pages** on touch screens. See [[Mobile]].
- Integrals with an upright `dx` now work. See [[Maths Engines]].

Version **1.2.0** adds:

- **Whiteboard tools.** Connectors that stay attached, text inside shapes, auto-complete arrows, sticky notes, frames and a presentation mode. See [[Whiteboard]].
- **Mind maps.** Keyboard-driven topic trees with four styles, three layouts, drag to re-parent and FreeMind and OPML import. See [[Mind Maps]].
- **Selection polish.** Rotate handle, lock, smart guides, Alt+drag copies, fit page, export selection and copy as image. See [[Whiteboard]].
- The new tools and settings are translated into all eight languages. See [[Languages]].

Next: more sharing routes, SymPy, a mobile build and native-speaker review of the translations. See [[Roadmap]].

Source: https://github.com/inalto/Mate

## Pages

- [[AI Tutor]] — setup, privacy, the Tutor settings, how checking works
- [[AI Providers]] — what Mate needs from an AI, every provider, local models, custom endpoints
- [[Sharing]] — share a book through a synced folder or Nextcloud, open `.mate` files
- [[Maths Engines]] — the Compute menu, Check locally, Wolfram|Alpha
- [[Languages]] — change the language, review status, contribute a translation
- [[Media]] — SVG, audio and video on a page: inserting, players, export, limits
- [[Whiteboard]] — connectors, shape text, notes, frames, presentation, lock, smart guides
- [[Mind Maps]] — keyboard-driven topic trees, styles, layouts, import
- [[Dictation]] — speech to text: setup, providers, privacy, platform notes, troubleshooting
- [[Code]] — running JavaScript, TypeScript and Python in code blocks
- [[Mobile]] — feasibility study for Android tablets and iPads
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
