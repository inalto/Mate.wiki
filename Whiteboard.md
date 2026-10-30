# Whiteboard

Version 1.2.0 adds whiteboard tools to the page: connectors, text inside shapes, auto-complete arrows, sticky notes, frames and a presentation mode, plus rotate, lock and smart guides. Mind maps have their own page: [[Mind Maps]]. Shortcuts are listed in [[Shortcuts]]; every one can be rebound.

## Connectors

Press **C** or use the Connector button. Drag from one element to another: the line binds to both ends and follows when either element moves, is resized, rotated or deleted (a deleted element frees its end where it was). Undo restores the binding.

- **Attach to:** shapes, text boxes, notes, tables, images and the other boxed elements, frames and mind maps. Not strokes and not other connectors.
- **Anchors:** while you drag, the element under the pointer shows four anchor dots (top, right, bottom, left). Within 10 screen pixels of one, the end snaps to it. Released elsewhere on the element, the end binds to "auto", which picks the side facing the other end and flips as things move. Released on empty space, the end stays free.
- **Routing:** straight, curved (the default) or elbow. Elbow routes leave each element perpendicular and avoid the two elements they join; there is no general obstacle avoidance.
- **Ends:** none, arrow, dot, bar or diamond at either end, from the line-ends panel (the same panel as for lines; see [[Ink Engine]]).
- **Style:** colour, width and dashed or solid, from the tool menu (the defaults) or the selection bar (the selected connector).
- **Handles:** a selected connector shows a square handle at each end. Drag one to re-attach or free that end.
- **Label:** double-click a connector, or use Add label in the selection bar. Enter commits, Escape cancels. Drag the label along the line to change where it sits.
- A drag shorter than 3 screen pixels adds nothing, Escape cancels, and the tool stays active after each connector.

## Text inside shapes

Double-click a closed shape (rectangle, ellipse, diamond, triangle, pentagon, hexagon, star and the rest), or select it and start typing. The text wraps inside the shape, is centred, and is clipped to the outline. Colour, size and alignment are in the selection bar. Lines and arrows carry no text; use a connector label. Text appears in PNG, SVG and PDF exports.

## Auto-complete arrows

Select one closed shape, text box or note with the cursor tool. Four small arrows sit just outside the middle of each side.

- **Click** an arrow and choose a shape, Text or Note: Mate adds it 80 units away in that direction, lined up on the axis, and joins the two with a connector in your default routing. The new element opens for typing.
- **Drag** an arrow: a connector follows the pointer. Release on an element to connect to it; release on empty space and the same choice appears there, and the new element is created at that spot.

Each creation is one undo step.

## Sticky notes and cards

The Note button (**Shift+N**) places a 200 by 200 note; click the canvas to place it. A note is an ordinary text box with a card, so editing, search, export and dictation work as they do for any text box.

Select any text box to get the **Card** menu in the selection bar: colour (yellow, orange, pink, green, blue, purple, grey, white, with light and dark variants), None to remove the card, corner radius (square, 8, 16), shadow (none, soft, paper) and border. The default colour of new notes is a setting (`defaultNoteColor`).

## Frames

Press **F** or use the Frame button. Draw a frame by dragging, or choose a preset placed at the view centre: Slide 16:9 (1280 by 720), Slide 4:3 (1024 by 768), Square (800) or A4 portrait (794 by 1123). The tool returns to the cursor after one frame.

- **Title and background:** frames are named "Frame n" and can be renamed; set a background from the selection bar.
- **Contents:** an element belongs to the smallest frame that contains its centre. Moving or duplicating a frame takes its contents with it (locked ones stay). Deleting a frame deletes only the frame. Resizing a frame does not scale its contents. **Select contents** selects everything inside.
- **Selecting:** a frame is picked by its border or its title; a click inside reaches what is inside.
- **Export frame…** exports just that frame as PNG, SVG or PDF.
- Frames sit behind other elements. They do not rotate.

## Presentation

With at least one frame on the page, press **Ctrl+Shift+P**, use the Present button, or choose Present from here in a frame's bar. The toolbar and selection chrome hide, the page becomes read-only, and the camera glides (300 ms) to the first frame with a 24 pixel margin.

- **Move:** Right arrow, Page Down or the Next button for the next frame; Left arrow, Page Up or Previous for the previous one; Home and End for the first and last. A Space tap also advances. Frames are shown in their order and the counter reads "n / total". The ends do not wrap.
- **Bar:** appears when the pointer moves and hides after two seconds. It has Full screen, a settings menu (Black background, Fit or Fill), the frame order list and Exit. Escape exits.
- **Fit or Fill:** Fit shows the whole frame; Fill zooms so the frame covers the screen and crops the overflow. Both are settings (`presentFill`).
- **Black background:** the desk and paper outside the current frame are painted black (`presentBlackBackground`, on by default); frame fills stay.
- **Frame order:** the order list reorders frames by dragging (mouse, pen or touch). One undo step, "Reorder frames". Frames without an order sort by creation time.
- Panning and zooming with Space, the wheel and pinch still work. Drawing, editing, paste and drop are blocked, and swipe to turn pages is off.

## Selection polish

- **Rotate:** a round handle 24 px above the selection turns it about its centre; Shift snaps to 15 degree steps and a badge shows the angle. Strokes rotate their points; shapes and boxes rotate by an angle. Frames and mind maps ignore rotation.
- **Lock (Ctrl+Shift+L, a toggle):** a locked element cannot be moved, resized, rotated, restyled, erased, deleted, aligned, grouped or picked by the lasso or marquee. It can still be clicked, which shows a lock glyph and an Unlock button. A copy of a locked element is unlocked.
- **Smart guides:** while you move or resize, edges and centres snap to other elements (8 screen pixels), and equal spacing between neighbours is marked with the gap length. Magenta guide lines show what matched. Hold **Ctrl (Cmd)** to suspend all snapping. A guide match wins over grid snapping. Turn them off under Settings, Paper (`smartGuides`).
- **Alt+drag** drags a copy. **Shift** while moving keeps to the dominant axis.
- **Fit page (Shift+1)** fits everything on the page (infinite canvas) or the current sheet (paper) with a 48 pixel margin; **Zoom to selection (Shift+2)** fits the selection. Both animate for 200 ms. The zoom level is also a menu with 100%, Fit page and Fit selection.
- **Export selection only:** a switch in the export dialog (enabled when something is selected) exports just the selection area to PNG, SVG or PDF.
- **Copy as image:** in the selection bar; puts a PNG on the clipboard. If the system refuses, a message says so.
