# Keyboard shortcuts

Press **?** anywhere in the editor to see the shortcuts that are in effect, or **Ctrl+K** to search pages and run actions. `Ctrl` means Cmd on macOS.

## Changing shortcuts

Settings, Keyboard shortcuts lists every action with its keys:

- **Change** starts capture: press the new combination. The keys replace the action's previous keys.
- **Unbind** removes the action's keys.
- **Reset** restores that action's defaults; **Reset all** restores every default.
- A combination already used by another action is refused, and the message names that action. Press another combination.

Rules:

- **Reserved, cannot be bound:** Escape, Tab and Enter in any combination; any combination with Space (Space is the pan key); a bare letter or digit, or a letter or digit with only Shift. A combination with Ctrl or Alt is allowed.
- **Fixed, cannot be changed:** Preset 1 to 9 (Alt+1 to Alt+9), Pan (hold Space) and Clear selection (Escape).
- A raw Ctrl key cannot be bound on macOS; use Ctrl, which is Cmd there.
- Editor shortcuts do nothing while a dialog or menu is open. While the search or the shortcut help is open, Ctrl+K and ? still work so you can close them.
- In a page window (a page opened with Open in new window), tab and sidebar shortcuts do nothing.

## Default bindings

### Tools

| Action | Keys |
|---|---|
| Pen | `P` |
| Highlighter | `H` |
| Eraser | `E` |
| Select (cursor) | `V` |
| Lasso | `L` |
| Shape | `S` |
| Text | `T` |
| Insert space | `N` |
| Preset 1 to 9 (fixed) | `Alt+1` to `Alt+9` |
| Pan, hold (fixed) | `Space` |

### Edit

| Action | Keys |
|---|---|
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Shift+Z` or `Ctrl+Y` |
| Copy | `Ctrl+C` |
| Cut | `Ctrl+X` |
| Paste | `Ctrl+V` |
| Duplicate selection (or page) | `Ctrl+D` |
| Delete | `Delete` or `Backspace` |
| Save now | `Ctrl+S` |

### Selection

| Action | Keys |
|---|---|
| Clear selection (fixed) | `Escape` |
| Select all | `Ctrl+A` |
| Deselect | `Ctrl+Shift+A` |
| Group | `Ctrl+G` |
| Ungroup | `Ctrl+Shift+G` |

### Arrange

| Action | Keys |
|---|---|
| Bring forward | `Ctrl+]` |
| Send backward | `Ctrl+[` |
| Bring to front | `Ctrl+Shift+]` |
| Send to back | `Ctrl+Shift+[` |

### View

| Action | Keys |
|---|---|
| Zoom in | `Ctrl+=` or `Ctrl+Shift+=` |
| Zoom out | `Ctrl+-` |
| Reset zoom | `Ctrl+0` |
| Toggle sidebar | `Ctrl+\` |

### Pages

| Action | Keys |
|---|---|
| Previous page | `Ctrl+PageUp` |
| Next page | `Ctrl+PageDown` |
| Duplicate page | none |
| Rename page | `F2` |
| Move page up | `Alt+ArrowUp` |
| Move page down | `Alt+ArrowDown` |
| Promote page | `Alt+ArrowLeft` |
| Demote page | `Alt+ArrowRight` |

### Tabs and windows

| Action | Keys |
|---|---|
| New tab | `Ctrl+T` |
| Close tab | `Ctrl+W` |
| Move tab left | `Alt+Shift+ArrowLeft` |
| Move tab right | `Alt+Shift+ArrowRight` |
| Open page in new window | `Ctrl+Shift+N` |

### General

| Action | Keys |
|---|---|
| Search and actions | `Ctrl+K` |
| Keyboard shortcuts (help) | `?` |

The defaults are defined in `src/keys/actions.ts`. Overrides are stored in `settings.json` under `keybindings`, and only the actions you change are written there.
