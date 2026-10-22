# Contributing

## Where things live

```
crates/mate-core/      pure Rust: model, geometry, settings, storage (SQLite), archive
src-tauri/             Tauri shell: commands, AppState, close gate, config, icons
src/                   React + TypeScript frontend (see Architecture)
docs/analysis/         behaviour specs the design was derived from
docs/superpowers/plans structured, task-by-task implementation plans per phase
docs/wiki/             source of these wiki pages
.github/workflows/     CI build matrix
```

## Conventions

- **TDD.** Write the failing test first, make it pass, then commit. Pure logic (geometry, stores, storage) is tested without a window or DOM.
- **Commits** use conventional prefixes (`feat:`, `fix:`, `test:`, `chore:`, `docs:`) with a scope where useful (`feat(canvas): …`).
- **The frontend never touches disk or SQLite directly** — add a Tauri command + an `src/ipc/*.ts` wrapper instead.
- **Types are mirrored by hand** between `crates/mate-core/src/model.rs` and `src/model/types.ts`; keep names, optionality and enum strings identical, and keep `DEFAULT_SETTINGS` equal to `Settings::default()`.
- **Page units everywhere** (1080 = sheet width). Colours are stored as light-theme hex.
- **Limits** (5000 elements per page, 50 000 points per stroke) are enforced in Rust before any write and in the editor store before any mutation.
- Keep files focused; `CanvasView.tsx` is wiring only — put logic in `canvas/*.ts`, `ink/*.ts` or `tools/*.ts`.
- All checks must be green before a PR: `npm test`, `npm run typecheck`, `npm run build`, `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`.

## Review process

Work is planned per phase as numbered tasks. Each task is implemented in isolation, reviewed for spec compliance and quality, fixed in bounded rounds, then the whole branch gets a final review before merge. Review findings that are deferred are listed in the plan ledger so they are not lost.

## Reporting bugs

Open a GitHub issue with: OS and version, input device (mouse / pen model), steps, what you expected, and — if ink was lost — the newest file from `<app_data_dir>/recovery/` (it contains only the unsaved strokes).
