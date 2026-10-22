# Mate

**Mate** is a local-first handwriting and math notes app for the desktop — Windows, macOS and Linux. Write with a pen on an endless canvas or on paged sheets, organise pages into books, sections and shelves, and keep everything on your own machine in a single SQLite file. No account, no cloud, no subscription.

It is built with **Tauri 2** (Rust shell + core crate) and a **React 19 / TypeScript** frontend. The ink pipeline is tuned for low-latency pen input: pressure, tilt, palm rejection, stroke stabilisation and a snapshot-cached Canvas2D renderer.

## Status

Phases 1 and 2 are complete (v0.2.0):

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

Planned next: an optional AI tutor behind a pluggable `Recognizer` trait (bring your own API key), importers for GoodNotes/Notability/OneNote, and polish. See [[Roadmap]].

Source: https://github.com/inalto/Mate

## Pages

- [[Architecture]] — crates, processes, IPC, rendering layers
- [[Data Model]] — books, sections, pages, elements, settings, storage
- [[Ink Engine]] — input pipeline, stabiliser, stroke geometry, rendering
- [[Building and Testing]] — prerequisites, dev loop, tests, release builds, CI
- [[Roadmap]] — phases and what each delivers
- [[Contributing]] — conventions, review process, where things live
