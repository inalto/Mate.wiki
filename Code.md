# Code

Code blocks can run JavaScript, TypeScript and Python (since v0.9.0). Plain text, C++ and Rust blocks can still be written and highlighted, but not run.

## Running

- Select a code block and press **Run** in the selection bar, or edit the block and press **Run** in its toolbar or **Ctrl/Cmd+Enter**.
- The output appears under the code and is saved in the block. Anything printed to standard error (and uncaught errors) is shown in red.
- The value of the last expression is printed like a console does, so `1 + 1` prints `2`. Promises are awaited.
- Output is capped: only the last 200 lines are kept in the block, with a line saying how many were dropped.
- **Clear output** removes the output. **Stop** ends a running block. A status pill shows Idle, Running or Loading Python.

## Time limit

A run is stopped after 10 seconds and the output says "Timed out after 10 s". Output printed before the timeout is lost. The time to load Python is not counted.

## State between runs

Each language has its own runtime for each open page, and it stays alive until you press **Reset runtime** (or close the page). Variables, functions and imports stay available to later blocks in the same language. In JavaScript, top-level `let`, `const` and `class` are kept as well (Mate rewrites them so they survive between runs; declarations inside blocks and functions keep their normal scope).

## TypeScript

TypeScript is turned into JavaScript by removing the types (no type checking) and then runs as JavaScript, sharing the JavaScript runtime.

## Python

Python runs on [Pyodide](https://pyodide.org), CPython compiled to WebAssembly. It is bundled with the app, about 14 MB, and starts the first time you run Python (a few seconds). Only the standard library is available: there is no pip, NumPy or other packages, and no network.

## Safety

Code runs in a background worker in the app's web view, not in your operating system: it cannot read your files or the notes database, and the app's security policy allows no network access for it. A run that never ends is stopped by the time limit.

## Limits and notes

- Output arrives when the run ends, not while it runs.
- Python on Android needs a reasonably current System WebView; on an old one the output shows a load error.
- Imports of other files and installing packages are not supported.

See also [[Data Model]] (the code block's `content`) and [[Architecture]].
