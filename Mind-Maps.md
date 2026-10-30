# Mind maps

A mind map is one element on the page holding a tree of topics. Press **M** or use the Mind map button (a click adds a map at the view centre in the last style you picked and opens its root topic for typing; with a map selected, the button opens the style menu). The tool key is `tool.mindmap` and can be rebound.

## Editing with the keyboard

Click a topic to focus it (a ring shows the focus). With a map selected and a topic focused:

| Key | Action |
|---|---|
| `Tab` | Add a child topic and edit it |
| `Shift+Tab` | Focus the parent |
| `Enter` | Add a sibling after; on the root, add a child |
| `Shift+Enter` | Add a sibling before |
| `Delete` or `Backspace` | Remove the topic and its subtree (not the root) |
| Arrow keys | Move between topics; Left and Right follow the side the topic is on |
| `F2` | Edit the topic text |
| any letter | Start editing with that letter |
| `Escape` | Clear the focus |

In the editor, Enter finishes, Shift+Enter adds a line, Escape restores the text you started with. Double-click a topic to edit it. Small plus buttons next to the focused topic add a child or a sibling; a toggle on each topic with children collapses or expands it, and a collapsed topic shows how many topics are hidden. Collapsing is saved with the map.

## Look and layout

- **Style** (selection bar or the toolbar menu): 1 Outline, 2 Filled, 3 Minimal (text with an underline), 4 Soft. Styles differ in node fill and stroke, root shape (pill or rounded), and line width.
- **Layout:** Right (the default), Left, or Balanced, which splits the first-level branches between both sides.
- **Branch colour:** each first-level branch takes a colour from a six-colour palette automatically and passes it to its descendants. Choose a different colour for the focused topic's branch from the selection bar, or Automatic to go back.
- Long topic text wraps at a maximum width. The map lays itself out again after every edit.

## Rearranging

Drag a topic onto another to make it a child of that one, with everything beneath it. The target is outlined while you drag; a topic cannot be dropped on itself or on its own descendants. Escape cancels. The root cannot be moved this way; drag the root (or the map from empty space inside it) to move the whole map.

## Import

The Mind map menu has **Import…** for FreeMind (`.mm`) and OPML (`.opml`) files, up to 2 MB. Text, folded nodes (FreeMind) and the outline structure are kept. A file with several top-level nodes gets a root named after the OPML title, or "Imported". A file Mate cannot read shows "Could not import this file".

## Good to know

- Mind maps can be selected, moved, copied, duplicated, locked, erased as a whole and exported (PNG, SVG, PDF). They ignore rotation.
- Connectors can attach to a mind map ([[Whiteboard]]).
- Storage and the tree format are described in [[Data Model]].
