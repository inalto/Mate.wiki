# Settings

Open **Settings** from the More menu in the top bar. The pane has a list of sections on the left, grouped as General, Appearance, Writing, Intelligence and System (the section names are translated; see [Languages](Languages)). The search box at the top finds settings by name, jumps to the first match and briefly highlights its row. Each row saves as you change it; sliders and colour pickers save after a short pause and when you leave them.

Settings are stored in `settings.json` in the app data folder. A value of the wrong type is replaced by its default, and the rest of the file is kept.

## Sections

### General
- **Language**: System (follows your OS), English, Italiano, Español, Français, Deutsch, Português (Brasil), 日本語 or 中文（简体）. The Spanish, French, German, Portuguese, Japanese and Chinese entries are machine translated and say so. Changes apply at once. See [Languages](Languages).
- **Handedness** (right or left): which side the sidebar and tool strips sit on.
- **Library view**: Recent, Shelves or A to Z.
- **Sidebar layout**: Split (sections and pages) or Stacked.
- **Shortcut hints**: Always, Until learned, or Never. Controls the tooltips on toolbar buttons; see [Keyboard shortcuts](Shortcuts).
- **Show zoom level**: a small zoom percentage in the editor.
- **Default export format**: PDF, PNG, SVG, LaTeX or Mate archive.

### Appearance

#### Theme
- **Theme**: Light, Dark, Sepia or High contrast.
- **Invert images in dark mode**: black-and-white images are inverted on dark themes.

#### Toolbar
- **Toolbar position**: Top, Bottom, Left or Right (`toolbarDock`). The same choice is in the **Move toolbar** menu at the end of the toolbar. On mobile only Top and Bottom take effect; a saved Left or Right shows as Top.

#### Paper and layout
- **Page mode**: Infinite (canvas) or Paper.
- **Background**: Blank, Ruled, Ruled (no margin), Grid, Uniform grid or Dot grid.
- **Page size**: A4, Letter, 16:9, 4:3 or Square. Applies to new paper-mode pages.
- **Orientation**: Portrait or Landscape. Applies to new paper-mode pages.
- **Align text to lines**: typed text snaps to the ruled lines.
- **Snap to grid**: shapes, strokes and moves snap to the grid background.
- **Smart guides**: while moving or resizing, snap to the edges, centres and spacing of other elements; hold Ctrl (Cmd) to suspend (`smartGuides`).

### Writing

#### Pen and stylus
- **Pen colour** and **Pen width**; **Highlighter colour** and **Highlighter width**.
- **Stroke stabilisation** (0 to 100): smooths wobble; higher values lag the pen slightly.
- **Fountain pen nib flatness** (0 to 100).
- **Pen haptics (Windows)**: a buzz while you ink and a click when a shape snaps, on pens that support it. Only shown on Windows. Not yet verified on haptic pen hardware.
- **Offer line ends after snapping**: when a stroke becomes a line or arrow, open the Line ends panel next to its end point (`lineCapsPopover`, on by default). The panel is also available from the selection bar.
- **Ink to shape**: hold the pen still at the end of a stroke to turn it into a shape. **Snap when lifting the pen** snaps it on release instead. **Hold time** is 300 to 2000 ms. A finger gets 8 px of wobble while it holds, the pen 2 px.
- **Scribble to erase** and **Scribble sensitivity** (Less, Standard, More).
- Defaults for new **text** (colour, size), **shapes** (type, stroke colour, fill colour, width, fill opacity) and the **eraser** (whole stroke or partial, width, erase shapes, erase images).

#### Pen buttons
- **Barrel button** and **Eraser end**: Eraser, Lasso or Nothing.

#### Gestures and touch
- **Palm rejection**: Off, Standard or High.
- **Finger action**: Automatic (a finger draws; fingers pan while you use a pen), Draw or Pan. Two fingers always pan and zoom. On tablets the toolbar has a finger button that cycles the three values.
- **Pinch to zoom**.
- **Mouse wheel**: pans the page or zooms.

#### Graphs
Saved graph presets, grouped by graph kind, with Rename and Delete. Presets are created from the graph editor's Presets row (name, Save, optionally including the expressions); the default checkbox there marks the preset new graphs of that kind start from. The setting is stored as `graphPresets`.

### Intelligence

#### Tutor and recognition
- **AI provider**: a short table of what Mate needs from an AI, then cards in three groups (Cloud services, On this computer, Custom). Each card shows what it needs, whether it can check handwriting, its cost and a **Get a key** link. Below the cards: **Model** (with **Fetch models**), **Address** (Ollama, LM Studio and Custom), **API key** (hidden for local providers), **Test connection**, and the permission to send ink to the provider. Nothing is sent until the permission is given and, for cloud services, a key is saved. Keys are stored in the system keychain. See [AI providers](AI-Providers).
- **Tutor**: read handwritten maths and point out mistakes. Needs AI set up.
- **When to check**: As I write, or Only when I ask.
- **Underline mistakes**, **Tick correct work**, **Show when checking**.

See [AI tutor](AI-Tutor) for what is sent and when.

#### Tutor interactions
- **Double-tap ink to ask** and **Hold the pen on ink to ask**.

#### Dictation
- **Speech service**: OpenAI, Groq, Mistral, Local server or Custom. Cards show the default model and a **Get a key** link; **Model** is empty for the default; **Address** applies to Local server and Custom.
- **API key** (optional for Local server and Custom): **Save** and **Remove**. Stored in the system keychain under `speech:<provider id>`.
- **Send recordings to the speech service**: the permission. Nothing is recorded or sent for transcription until it is on and a service is set up. **Test** checks the setup.
- **Convert spoken maths to notation** (on by default): a dictated equation becomes an equation box (or notation text inside a text box). The rewriting is local.
- **Tidy dictation with the AI assistant** (off by default): sends the transcribed text, never the audio, to the AI provider to fix punctuation and write maths with LaTeX. Needs the AI permission and a key.

See [Dictation](Dictation).

#### Maths engines
- **Wolfram|Alpha AppID**: **Save**, **Remove** and **Test**. The AppID is stored in the system keychain (account `wolframalpha`).
- **Send typed maths to Wolfram|Alpha when I ask**: the permission. Off by default; nothing is sent until it is on and you choose **Ask Wolfram|Alpha**.
- A link to get a free AppID. The offline Compute Engine needs no setup.

See [Maths engines](Maths-Engines).

### System

- **Keyboard shortcuts**: change, unbind or reset each shortcut, and reset all. See [Keyboard shortcuts](Shortcuts).
- **Trash**: keep deleted items for 7, 14, 30, 60 or 90 days, or forever.
- **Backup**
  - **Download backup** asks where to save, then writes one zip with every book (`books/NN-title.mate` and a `backup.json`). The zip itself is not importable: to restore, unzip it and import each `.mate` file. Books whose archive would exceed 512 MiB (large videos) are left out and listed under the button. The backup is streamed to disk one book at a time.
  - **Reset local data** asks for confirmation. It writes a recovery zip of your data first, deletes the library, settings and assets on this device, and restarts into the welcome flow. API keys in the system keychain are kept. If the recovery zip cannot be written, nothing is deleted.
- **Sharing**: sign in to **Nextcloud** (server address, then approve in your browser) or sign out. The app password goes to the system keychain (account `nextcloud`). See [Sharing](Sharing).
- **Updates**: **Check for updates on startup**, the version check and install. See [Updates](Updates).
- **About**: the app version, and **Show welcome again**.

## Key reference

Defaults are the values in `src/model/constants.ts`; Rust reads the same values (a test checks that they match).

| Key | Setting | Default |
|---|---|---|
| `theme` | Theme | `light` |
| `invertImagesInDarkMode` | Invert images in dark mode | `true` |
| `handedness` | Handedness | `right` |
| `libraryView` | Library view | `recent` |
| `sidebarLayout` | Sidebar layout | `split` |
| `shortcutHintMode` | Shortcut hints | `always` |
| `showZoomIndicator` | Show zoom level | `false` |
| `language` | Language | `system` |
| `defaultExportFormat` | Default export format | `pdf` |
| `defaultPageMode` | Page mode | `canvas` (Infinite) |
| `defaultBackground` | Background | `ruled` |
| `defaultPageAspectRatio` | Page size | `a4` |
| `defaultPageOrientation` | Orientation | `portrait` |
| `alignTextToLines` | Align text to lines | `true` |
| `snapToGrid` | Snap to grid | `false` |
| `smartGuides` | Smart guides | `true` |
| `defaultConnectorMode` | Connector routing (set from the Connector tool menu) | `curve` |
| `defaultConnectorColor` | Connector colour (Connector tool menu) | `#000000` |
| `defaultConnectorWidth` | Connector width (Connector tool menu) | `3` |
| `defaultConnectorDash` | Connector dash, `solid` or `dashed` (Connector tool menu) | `solid` |
| `defaultNoteColor` | Colour of new sticky notes: `yellow`, `orange`, `pink`, `green`, `blue`, `purple`, `grey` or `white` | `yellow` |
| `presentBlackBackground` | Presentation: paint outside the frame black (Present bar menu) | `true` |
| `presentFill` | Presentation: fill the screen with the frame instead of fitting it (Present bar menu) | `false` |
| `toolbarDock` | Toolbar position | `top` |
| `defaultPenColor` | Pen colour | `#000000` |
| `defaultPenWidth` | Pen width | `4.11` |
| `defaultHighlighterColor` | Highlighter colour | `#FDE047` |
| `defaultHighlighterWidth` | Highlighter width | `20.06` |
| `strokeStabilization` | Stroke stabilisation | `35` |
| `fountainPenNibFlatness` | Fountain pen nib flatness | `35` |
| `penHaptics` | Pen haptics (Windows) | `true` |
| `inkToShape` | Ink to shape | `true` |
| `lineCapsPopover` | Offer line ends after snapping | `true` |
| `inkToShapeSnapsOnRelease` | Snap when lifting the pen | `false` |
| `inkToShapeDwellMs` | Hold time | `750` |
| `graphPresets` | Graph presets | `[]` (empty) |
| `scribbleToErase` | Scribble to erase | `true` |
| `scribbleEraseSensitivity` | Scribble sensitivity | `standard` |
| `defaultTextColor` | Text colour | `#000000` |
| `defaultTextSize` | Text size | `21.77` |
| `defaultShapeType` | Shape type | `rectangle` |
| `defaultShapeStrokeColor` | Shape stroke colour | `#000000` |
| `defaultShapeFillColor` | Shape fill colour | `transparent` |
| `defaultShapeStrokeWidth` | Shape width | `2` |
| `defaultShapeFillOpacity` | Shape fill opacity | `1` |
| `defaultEraserType` | Eraser type | `stroke` (whole stroke) |
| `defaultEraserWidth` | Eraser width | `20` |
| `eraserEraseShapes` | Erase shapes | `true` |
| `eraserEraseImages` | Erase images | `false` |
| `penBarrelButtonAction` | Barrel button | `eraser` |
| `penEraserButtonAction` | Eraser end | `eraser` |
| `palmRejection` | Palm rejection | `high` |
| `fingerAction` | Finger action | `auto` |
| `pinchToZoom` | Pinch to zoom | `true` |
| `scrollBehavior` | Mouse wheel | `pan` |
| `tutorEnabled` | Tutor | `true` (takes effect once AI is set up) |
| `tutorMode` | When to check | `live` |
| `tutorUnderlineErrors` | Underline mistakes | `true` |
| `correctnessMode` | Tick correct work | `false` |
| `tutorShowChecking` | Show when checking | `true` |
| `tutorDoubleTapAsk` | Double-tap ink to ask | `true` |
| `tutorHoldToAsk` | Hold the pen on ink to ask | `true` |
| `aiProvider` | AI provider (any id from [AI providers](AI-Providers); an unknown id falls back to Anthropic) | `anthropic` |
| `aiModel` | AI model (empty uses the provider default) | `""` |
| `aiBaseUrl` | AI address (Ollama, LM Studio, Custom; empty uses the provider default) | `""` |
| `aiConsent` | AI permission (set in Tutor and recognition) | `null` (not given) |
| `speechProvider` | Speech service (an unknown id falls back to OpenAI) | `openai` |
| `speechModel` | Speech model (empty uses the service default) | `""` |
| `speechBaseUrl` | Speech address (Local server, Custom; empty uses the default) | `""` |
| `speechConsent` | Send recordings to the speech service | `null` (not answered) |
| `wolframConsent` | Send typed maths to Wolfram\|Alpha when I ask | `false` |
| `trashRetentionDays` | Keep deleted items for | `30` |
| `keybindings` | Keyboard shortcut overrides (Keyboard shortcuts) | `[]` |
| `checkUpdatesOnStartup` | Check for updates on startup | `true` |

Set by the app, not in the pane:

| Key | Default | Purpose |
|---|---|---|
| `settingsVersion` | `1` | Format version of `settings.json` |
| `dismissedHints` | `{}` | Shortcut hints the user has learned |
| `staticSnapshotCache` | `true` | Cache of rendered page snapshots |
| `conversionEnabled` | `true` | Ink conversion |
| `tutorVerdictChangeGate` | `enforce` | Tutor verdict change gate |
| `recentColors` | `[]` | Recent colours |
| `toolbarPresets` | five pen, highlighter and fountain pen presets | Toolbar presets |
| `onboardingDone` | `false` | Welcome flow finished |
| `lastSeenVersion` | `""` | Version whose What's new notes were last shown |
| `playgroundPageId` | `null` | The Playground page |
