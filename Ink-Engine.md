# Ink Engine

Everything under `src/ink/` is pure TypeScript (no React, no DOM) and unit-tested with vitest. `src/canvas/` wires it to pointer events and the canvases.

## Input (`canvas/input.ts`)

- Pointer events with **pointer capture**; `getCoalescedEvents()` points are committed, `getPredictedEvents()` points only feed the live preview.
- `PointerInfo { pointerType, buttons, isBarrel, isEraserEnd }` — bitmask tip 1, barrel 2, eraser 32. Barrel / eraser-end actions come from settings (`eraser | cursor | lasso | pan | none`) and act as a temporary tool while held.
- **Palm rejection** (`off | low | high`, default high): a touch is rejected when `radius·2 > 20 px` (high) / 40 px (low); high also rejects multi-touch *drawing* (a second finger may still pinch/pan). Touch is suppressed while a pen is down and for 2 s after the pen lifts or hovers.
- Finger action (`fingerAction`: Automatic / Draw / Pan, default Automatic): a finger draws by default, unless a pen was used in the last 2 s (Automatic) or Pan is chosen; two fingers always pan and pinch-zoom (0.1×–10×). Hold-to-shape works with a finger too; its dwell slop is 8 px for touch (2 px for pen and mouse).
- **Swipe to turn pages** (v1.1.0, touch only, page-mode pages only): a quick horizontal one-finger swipe, when the sheet edge in that direction is already in view, turns the page. Leftward goes to the next page, and on the last page it creates a new page at the end of the section; rightward goes to the previous page. It never applies in canvas mode and has no setting. A swipe that starts while zoomed in on the middle of the sheet pans as before.
- Robustness: `lostpointercapture`, hover with no buttons, or a new pointer-down while a stroke is open all end/cancel the stale stroke so input can never get stuck; captures the adapter releases itself are ignored.

## Stabiliser (`ink/stabilize.ts`)

Exponential lag in page units, zoom-aware (strength `s` 0–100, default 35):

```
l = (s/100) · 6 / zoom
d = |p − prev|
u = 1 − exp(−d / l)          c = 1 − exp(−d / (0.7·l))
out.xy       = prev.xy + u · (p.xy − prev.xy)
out.pressure = prev.pressure + c · (p.pressure − prev.pressure)
```

The first point passes through; strength 0 is the identity.

## Pen styles (`ink/strokePoints.ts`)

Built on the `perfect-freehand` package. `penParams(style, size, realPressure, sharpness)`:

| Style | thinning | smoothing | streamline | taper | render |
|---|---|---|---|---|---|
| pen | 0 | .5 | 0 | – | capsule runs (constant width) |
| pencil | .1 | .9 | .4 | – | capsule runs |
| fountain-pen (real pressure) | .7 | .6 | .55 | 5·(sharpness/0.9), linear | outline fill |
| fountain-pen (simulated) | .65 | .75 | .65 | 20·(sharpness/0.9), ease t³ | outline fill |
| highlighter | 0 | .5 | .5 | – | outline fill, α .5, `multiply` (light) / `screen` (dark) |

Real pressure is detected when any point has non-zero tilt or `|pressure − 0.5| > 0.015`. Fountain pen additionally smooths pressure (`p = .35·p + .65·prev`) and applies **nib flatness** `pressure *= sqrt(sin²(θ−nib) + (1−f)²·cos²(θ−nib))` (nib 45°, `f` = setting/100 capped at .9).

## Geometry

- **Resampling** (`ink/resample.ts`): Catmull-Rom → cubic Bézier fit, tangent clamp 1.26·chord, corners at turns > π/3 get flat tangents, adaptive subdivision (chord deviation 0.08 u, max 6° per step, ≤32 subdivisions per segment, ≤200k points). Then Ramer–Douglas–Peucker with `ε = 0.25 / 2^ceil(log2 zoom)` (clamped 2^±8); kept points keep their attributes.
- **Capsule runs** (`ink/capsuleRuns.ts`): discs `{x,y,r}` from the streamlined points are merged into polylines of near-constant width; a new run starts when `r` leaves `[min − tol, max + tol]`, `tol = max(0.05, 0.06·minR, simplifyEps)`; run width = `rmin + rmax`. Drawn with round caps and joins — far cheaper than filling an outline polygon per stroke.
- A single-point stroke renders as a filled disc.

## Snapped shapes and line ends

When a stroke snaps to a shape (`canvas/inkSnap.ts`, `shapes/recognize.ts`), a straight stroke becomes a `line` and a chevron stroke an `arrow`. After the snap commits, if `lineCapsPopover` is on, `canvas/CanvasView.tsx` opens the **Line ends** popover (`components/LineCapsPopover.tsx`, state in `stores/lineCaps.ts`) at the line's end point. It closes on the next pointer-down on the canvas, Escape, or 5 s without interaction. The selection bar's **Line ends** button opens it for a single selected line or arrow. A choice calls `setLineCaps(id, caps)`, one history entry named Line ends.

`shapes/geometry.ts` `shapeOutline` returns the shaft plus one polyline per cap (`capOutline(kind, at, dir, width)`): the arrow head as before, a 16-segment dot, or a bar perpendicular to the shaft. `renderers/shape.ts` fills arrow and dot caps with the stroke colour and strokes bars; SVG, PDF and thumbnails go through the same outline. `effectiveCaps(el)` in `model/content.ts` turns a legacy `arrow` without caps into an end arrow.

## Rendering (`canvas/snapshot.ts`, `canvas/CanvasView.tsx`)

Two stacked canvases:

1. **Static layer** — a `SnapshotCache` bitmap sized viewport + 200 px margin, in device pixels at the current zoom. Committed elements are appended incrementally; pan blits; zoom does a scaled blit, then a full re-raster 150 ms after the gesture settles. Only elements inside the (expanded) viewport — from the spatial index — are drawn.
2. **Interaction layer** — the stroke in progress, selection bounds, eraser cursor, lasso path. One `requestAnimationFrame` draw per frame.

Backgrounds (`canvas/background.ts`) are generated as pure line/dot lists for the visible clip; in page mode sheets are drawn with rounded corners and the pattern is clamped to each sheet.

## Theme ink map (`ink/theme.ts`)

Stored colours are light-theme values. `mapInkColor(hex, theme)` is the identity for light/sepia; for dark/high-contrast it applies the 16-pair table and flips near-black (all channels < 40) to white and near-white (> 215) to black.

## Editing tools (`src/tools/`)

- **Eraser**: `stroke` mode removes an element if any segment is within `radius + width/2` (radius = eraser width / 2 / zoom, so it's constant on screen); `partial` splits polylines at the circle and drops fragments shorter than 2 points. Never touches text boxes or tables; shapes/images follow settings. One history entry per drag.
- **Lasso**: the direction of the loop picks the mode. A **clockwise** loop selects what is inside: an element is selected when its bbox centre is inside the polygon or ≥ 50 % of its points are. An **anticlockwise** loop selects everything it **touches**: a stroke the loop crosses, a box the loop passes through, or an image the loop is drawn inside. The outline is dashed in touch mode. Move, scale and rotate are pure functions; duplicate offsets +20,+20.
- **History**: `add | delete | update{before,after}` actions, multi-action entries, 100 entries / 50 MiB with oldest-first eviction; undo/redo apply inverse actions through the store (which persists them) and refuse entries that would exceed the page limit.
- **Shortcuts**: data-driven map (`src/keys/shortcuts.ts`); Ctrl ⇒ Cmd on macOS; ignored while typing in text inputs but active over sliders and checkboxes.
