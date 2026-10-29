# Building and Testing

## Prerequisites

| Platform | Needs |
|---|---|
| All | Node.js 24 + npm, Rust stable (`rustup`) |
| Windows | Visual Studio 2022 Build Tools with the **Desktop development with C++** workload (MSVC + Windows SDK); WebView2 runtime (preinstalled on Windows 11) |
| macOS | Xcode Command Line Tools (`xcode-select --install`) |
| Linux (Debian/Ubuntu) | `libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf libgtk-3-dev` |

The Tauri CLI is a dev dependency (`npx tauri …` / `npm run tauri …`); nothing global is required.

## Development loop

```bash
npm install
npm run tauri dev        # Vite on :5173 + the desktop window, hot reload for the frontend
```

Rust changes rebuild the shell automatically. App data lives in the platform app-data directory under `com.mate.notes` (e.g. `%APPDATA%\com.mate.notes` on Windows); the path is printed on startup.

Set `MATE_DATA_DIR` to a folder to run a build against a throwaway profile (an empty folder shows the welcome flow; useful for screenshots and demos). Without it the app uses the normal app-data folder.

> The Tauri CLI sometimes reformats `src-tauri/Cargo.toml` on `tauri dev`. Revert that with `git checkout -- src-tauri/Cargo.toml` before committing.

## Tests and checks

```bash
npm test                                              # vitest (jsdom), frontend unit tests
npm run typecheck                                     # tsc on app + node configs
npm run build                                         # production frontend bundle
cargo test --workspace                                # mate-core + src-tauri tests
cargo clippy --workspace --all-targets -- -D warnings
```

Conventions: tests sit next to the code in `__tests__/` folders (TS) or `tests/`/`#[cfg(test)]` (Rust); geometry and store logic are tested without the DOM; IPC is mocked with `vi.mock("../ipc/…")`.

## Android

Mate builds for Android tablets from Windows, macOS or Linux.

1. Install **JDK 17** (for example Eclipse Temurin) and set `JAVA_HOME` to it.
2. Install the Android **SDK command-line tools** (with Android Studio or the standalone zip) and set `ANDROID_HOME` (Windows: usually `%LOCALAPPDATA%\Android\Sdk`). Then install the packages (the app compiles against 37, plugin libraries against 36):

   ```bash
   sdkmanager "platform-tools" "platforms;android-35" "platforms;android-36" "platforms;android-37.0" "build-tools;35.0.1" "ndk;27.2.12479018"
   ```

3. Set `NDK_HOME` to `$ANDROID_HOME/ndk/27.2.12479018` and put `$ANDROID_HOME/platform-tools` (for `adb`) on `PATH`.
4. Add the Rust targets:

   ```bash
   rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
   ```

5. Build or run:

   ```bash
   npm run tauri android build -- --apk --target aarch64          # release APK for arm64 tablets
   npm run tauri android build -- --apk --debug --target x86_64   # debug APK for the emulator
   npm run tauri android dev                                      # run on an emulator or a connected tablet
   ```

   APKs land under `src-tauri/gen/android/app/build/outputs/apk/`. Install one with `adb install -r <apk>`; the debug build's package is `com.mate.notes.debug`.

The Gradle project is committed in `src-tauri/gen/android`. The release APK is signed only when `src-tauri/gen/android/key.properties` exists (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`; gitignored); otherwise it is unsigned. Check the signature with `$ANDROID_HOME/build-tools/35.0.1/apksigner verify --print-certs <apk>`. The Tauri CLI may add `features = []` to `tauri-build` in `src-tauri/Cargo.toml`; revert it before committing. The CI signing secrets are described in the README ("Android signing").

## Release build

```bash
npm run tauri build
```

Produces installers under `target/release/bundle/` (the Cargo workspace puts `target/` at the repo root): NSIS `.exe` and `.msi` on Windows, `.dmg`/`.app` on macOS, `.deb`/`.rpm`/`.AppImage` on Linux.

## CI

`.github/workflows/build.yml` runs on every push and pull request on a Windows / macOS / Ubuntu 22.04 matrix: Rust tests and clippy, `npm ci`, typecheck, vitest, frontend build, then `npm run tauri build`, uploading the bundles as workflow artifacts. `.github/workflows/release.yml` runs on a tag: the desktop installers, plus an `android` job that builds the signed APK and uploads it to the same draft release (its build steps are skipped when the `ANDROID_KEYSTORE_BASE64` secret is not set).

## Troubleshooting

- **`linker link.exe not found`** (Windows): the MSVC C++ toolset is missing — install the Build Tools workload above and open a new shell.
- **Blank window in `tauri dev`**: check the dev CSP (`app.security.devCsp` in `src-tauri/tauri.conf.json`) allows `ws://localhost:5173`.
- **Could not close safely toast**: Mate could not persist pending strokes; a recovery JSON is written to `<app_data_dir>/recovery/`. "Close anyway" closes regardless.
