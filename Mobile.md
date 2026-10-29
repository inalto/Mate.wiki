# Mobile

## Status (v0.9.0)

**Android tablets: built in v0.7.0.** Mate installs on Android 7.0 (API 24) and later as a signed APK for 64-bit ARM, attached to each GitHub release (sideload it; there is no store listing yet). It has been tested on Android 16 (API 36, emulator) only: older versions are untested, and the Android System WebView must be reasonably current.

Since v0.8.0 a finger draws by default (Finger action: Automatic, Draw or Pan, with a toolbar toggle), hold-to-shape works with a finger, there are six more paper templates behind the Paper button, and the launcher icon is the Mate logo. Real pen hardware is still untested.

Since v1.1.0, on a touch screen a quick one-finger swipe sideways turns the page when the sheet edge is in view (left for next, which adds a page at the end of the section; right for previous). It works on pages only, never in canvas mode, and has no setting. The lasso outline is dashed in touch mode, and an anticlockwise loop selects everything it touches (see [[Ink Engine]]). The swipe and lasso feel are not yet verified on a real device.

What works:

- The whole app in one webview: library, the ink canvas, typed maths, graphs, PDFs (pdf.js legacy build for older WebViews), the AI tutor and the maths engines.
- Pages open in place instead of in separate windows; the chrome is laid out for a tablet; pending strokes are saved when the app goes to the background.
- Open and Import through the system file picker; `content://` files are copied into the app's `incoming/` folder before use.
- Exports (PNG, SVG, PDF, LaTeX, `.mate`) go out through the Android share sheet.
- A `platform_info` command tells the frontend it is on mobile (`src/platform.ts`), which hides desktop-only items such as the updater and page windows.

Known limitations:

- Files picked or opened on Android are titled by the provider's document id; there is no display-name lookup yet.
- The Files app does not offer Mate for `.mate` files (Android reports them as `application/octet-stream`), and "Share to Mate" from other apps is not handled.
- API keys are stored in `keys.json` in the app-private data folder, not in the Android Keystore.
- No in-app updater: updates come from the next APK (or a store later).
- Tested on the API 36 (Android 16) tablet emulator only, not on real tablets with a pen or on older Android versions.
- Opening a file that is too large (over 200 MiB) or unreadable shows nothing (the open is dropped silently).

**iPad: not built.** It is still a study; the sections below remain the plan for it. Android build steps are in [[Building and Testing]].

## The original study

A feasibility study for running Mate on Android tablets and iPads, written before the Android build. Items marked *(to be verified)* come from general knowledge, not from the research behind this page.

## Summary

Mate can run on Android tablets and iPads with **Tauri 2 mobile**, and the Rust core stays as it is. Estimated cost is 4 to 6 person-weeks for both platforms, plus store lead times. Do Android first (it builds from Windows), then iPad. A PWA or Capacitor port is not recommended.

## What already fits

- `crates/mate-core` has no Tauri dependency. SQLite, the model, settings and archive code carry over unchanged.
- `rusqlite` with the `bundled` feature compiles for the Android NDK and for iOS.
- `reqwest` with rustls works on both. Use `webpki-roots` so Android needs no JNI setup for the platform verifier.
- API keys already sit behind the `KeyStore` trait, so a mobile implementation slots in.
- Strokes are batched on pen-up through the write-behind queue. Tauri's IPC is weak for large binary payloads (tauri-apps discussion #11915), but Mate does not send per-`pointermove` calls, so this is fine.
- Opened files already arrive as events and are parked in state until the UI polls for them. Mobile needs the same flow.
- Plugins with mobile support include dialog, opener, fs, store, os, log, http and haptics.

## What must change

| Area | Today | On mobile | Effort |
|---|---|---|---|
| Toolchain | Desktop Rust + Node | Android Studio, SDK, NDK, JDK 17, `ANDROID_HOME`/`NDK_HOME`, four Android Rust targets; `#[cfg_attr(mobile, tauri::mobile_entry_point)]` | 2-3 days |
| Desktop-only plugins | updater, window-state, single-instance | Gate behind `cfg(desktop)`. Stores replace the updater | 0.5 day |
| Windows haptics | `windows` crate | Gate behind `cfg(windows)`. Optional: the `haptics` plugin | 0.5 day |
| Database and paths | `app_data_dir` | Same path API; check WAL and file locations on both OSes | 3-4 days with IPC |
| Secrets | `keyring` (OS keychain) | `keyring` 4.x is split into `keyring-core` plus per-platform store crates; the Android store needs JNI context init. Alternatives: `tauri-plugin-stronghold` (heavy) or a small plugin over iOS Keychain / Android Keystore | 2 days per platform |
| Windows | Page windows, 900x600 minimum | One webview only. Open pages in place; remove the minimum size | 1-2 days |
| Pen, viewport, touch | Desktop pointer handling | `viewport-fit=cover`, safe-area insets, soft keyboard, canvas CSS (below) | 3-5 days |
| File open | `RunEvent::Opened` with paths | `bundle.fileAssociations` (Android needs a mimeType, Apple needs an exported UTI for `.mate`). URIs are `content://` (Android) and security-scoped URLs (iOS); read them through plugin APIs, not `std::fs` | 2-3 days |
| Share/export | Save dialog | No official share-sheet plugin. Use a community one (`tauri-plugin-sharekit` is pre-release; `tauri-plugin-share`) or a small custom plugin (`UIActivityViewController`; `Intent.ACTION_SEND` + FileProvider) | 1-2 days per platform |

Canvas CSS: `touch-action: none`, `-webkit-touch-callout: none`, `user-select: none`.

## Pen input on tablets

| | Android (System WebView, Chromium) | iPad (WKWebView) |
|---|---|---|
| `pointerType: "pen"` | Yes | Yes |
| Pressure, tilt | Yes | Yes |
| Twist / barrel roll | Yes | No. Pencil Pro roll is an open WebKit request (bug 296943) |
| `getCoalescedEvents` | Yes | Reported missing (Apple forums, iPadOS 17 era). Re-test |
| `getPredictedEvents` | Yes | Not confirmed |
| Hover | S Pen hover works | Pencil hover: *(to be verified)* |
| Quirks | Palm rejection varies by device | Disable Scribble and the long-press loupe on the canvas |

Android should match desktop Chrome. On iPad, samples may arrive at display rate. The stabiliser in `src/ink/stabilize` has to compensate, so test it on real hardware before tuning anything.

## Build and distribution

| | Android | iPad |
|---|---|---|
| Host | Windows works | Mac + Xcode required; no iOS build from Windows |
| Commands | `tauri android init/dev/build` | `tauri ios init/dev/build` |
| Rust targets | `aarch64-linux-android`, `armv7-linux-androideabi`, `i686-linux-android`, `x86_64-linux-android` | `aarch64-apple-ios`, `aarch64-apple-ios-sim` |
| Package | AAB with Play App Signing | Signed archive via Xcode |
| Account | $25 one-time | Apple Developer Program, $99 per year |
| Gate | New personal accounts need a closed test: 12+ testers for 14 days. Data safety form | TestFlight, privacy labels, App Review. WKWebView apps are accepted |

There is no in-app updater on mobile. The stores deliver updates.

## The alternative we rejected

A PWA or Capacitor shell with the Rust core compiled to WASM.

- `rusqlite` does not target `wasm32`. Storage would move to sqlite-wasm on OPFS or wa-sqlite.
- `keyring` has no browser equivalent.
- `reqwest` on top of `fetch` runs into CORS for the AI providers.
- Safari PWAs can have storage evicted and cannot register file associations.
- Estimated 6 to 10 weeks, and weaker on iPad.

It would be a rewrite of the parts that make Mate local-first. Not recommended.

## Plan in steps

**Android first (about 1 to 2 weeks)**

1. Install the toolchain and run `tauri android init`. Get the current app to boot on an emulator.
2. Add `mobile_entry_point`; gate desktop plugins, page windows and haptics.
3. Check the database path, WAL and the IPC batching on a device.
4. Tablet UI pass: safe areas, keyboard, canvas CSS, compact toolbar, no page windows.
5. Secrets through the `KeyStore` trait.
6. File open (`content://`) and share.
7. Closed test on Play (14 days).

**iPad second (about 1 to 2 more weeks)**

1. Get a Mac, Xcode and an Apple Developer account. Run `tauri ios init`.
2. Keychain plugin behind `KeyStore`.
3. Pencil testing, then stabiliser tuning without coalesced events.
4. Exported UTI, security-scoped URLs, share sheet.
5. TestFlight, then App Review.

## Open questions to verify on hardware

- Does iPadOS now expose `getCoalescedEvents` in WKWebView? If not, how visible is the loss at fast strokes?
- Pencil hover and Pencil Pro squeeze or roll: any web-visible signal?
- Is palm rejection reliable in the Android WebView on Samsung and non-Samsung tablets?
- Input latency on a mid-range Android tablet, snapshot cache memory use on a 12-inch iPad.
- Does `keyring` 4.x with the Android store work in a Tauri activity, or is a plugin simpler?
- How big is a `.mate` archive that opens from `content://` without a copy to cache?
- Does the Play Data safety form need extra answers for the optional AI tutor?
