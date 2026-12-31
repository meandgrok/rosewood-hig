# 04 · Interaction and components

These rules govern how Rosewood OS and its ROMs behave. They are small, and they are not optional: together they are what makes the desk feel predictable and calm.

## 1. Toggle symmetry

If a button opens a panel, drawer, settings view, menu, popover, or expanded section, clicking that same button again closes it.

- The rail-collapse icon collapses the rail, and expands it again.
- The `⋯` button opens the overflow menu, and closes it.
- The cartridge icon opens the cartridge menu, and closes it.
- `~` opens Mira Terminal, and closes it.

Reflect the state with `aria-expanded`, and style the open state with `--dex-role-select`.

## 1a. Form toggles and inline forms (locked Dec 28, 2026)

Form toggles share one consistent style across a ROM, and forms open inline rather than in popovers.

- Every control that opens a form inside a ROM uses the same quiet toggle style (for example the quiet bronze pill with a `+` that becomes `−` while open), even if one used to be a dotted-underline link and another a button.
- The form opens inline, directly under the toggle that opened it, and pushes the content below it down. It does not float over the ROM as a popover or modal.
- The toggle keeps toggle symmetry and sets `aria-expanded`.

## 2. Hide unavailable actions

Never show a button or option that cannot be completed in the current state. Hide it; do not show it disabled or greyed out.

- **Open Help booklet** is absent from the cartridge menu when the ROM has no booklet.
- **Convert to Rose** appears only while the open file is not yet a Rose format.
- In the Store, **Update all** is hidden when fewer than two updates are pending, and the Updates badge is hidden at zero.
- In a spellcheck menu, suggestions that do not apply are not listed.

## 3. Shared SVG action-icon vocabulary

Use one consistent Rosewood OS SVG icon vocabulary across all ROMs, in the same clean line language as the Start Menu icons. This avoids both text-button clutter and hiding everyday actions in menus.

The kit, its geometry, and its markup are in [05 · Action icons](05-action-icons.md), and the sprite is [`assets/rosewood-action-icons-sprite.svg`](assets/rosewood-action-icons-sprite.svg). Every icon inherits `currentColor`. Only the primary action, and the signature **Convert to Rose**, carry accent color.

## 4. Right-click menus

Right-click menus are compact, quiet, and legible.

| Property | Standard |
|---|---|
| Row height | 27px |
| Type size | 12px |
| Rim | A crisp 1px elevated rim in gold (Orbital Obsidian) or bronze (Solar Alabaster), from the skin's menu and toast edge tokens |
| Radius | 10px, with about 5px of padding inside the menu |
| Icons | Each action shows its matching Rosewood SVG icon beside its label, about 14px, so the menu teaches the shared icon vocabulary |
| Shortcuts | Shown quietly at the right end of the row |
| Separators | A 1px hairline using `--dex-role-menu-sep` |
| Destructive actions | Label and icon in the skin's danger color |

Right-clicking a row opens the menu for that row, not for whatever was selected before.

**Spellcheck.** Text fields keep built-in spellcheck, and spelling suggestions appear in the same Rosewood menu style, with the same rows, icons, and rim. Never fall back to an unstyled browser menu as the ROM's own design.

## 5. No native tooltips or system dialogs

There are zero browser-default `title` tooltips and zero native `alert`, `confirm`, or `prompt` dialogs anywhere in Rosewood OS or its ROMs. Every hover tooltip and every modal is a custom, skin-styled Rosewood component drawn with Mira DSC tokens.

**Tooltips.** Use `data-tip` instead of `title`, and keep `aria-label` for assistive technology:

```html
<button type="button" class="rw-action-btn" data-tip="Pop onto desk" aria-label="Pop onto desk">
  <svg class="rw-ic" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="assets/rosewood-action-icons-sprite.svg#rw-ic-pop"/></svg>
</button>
```

Tooltips use `--dex-role-tip`, `--dex-role-tip-ink`, and `--dex-role-tip-edge`. Long paths wrap instead of spilling out of the tooltip.

**Dialogs.** On the desk, use the shared modal. Each method returns a Promise:

```js
const ok = await RosewoodModal.confirm({ title: "Move to Trash?", message: "You can restore it later.", ok: "Move to Trash", danger: true });
await RosewoodModal.alert({ title: "Couldn't save", message: "Please try again in a moment." });
const name = await RosewoodModal.prompt({ title: "Rename", message: "New name", value: "notes" });
```

A ROM that also runs outside Rosewood OS provides its own skin-styled modal with the same behavior. The confirming button in a dialog uses the `--dex-role-cta-*` primary treatment.

## 6. Standardized toasts and the Mira Terminal session log

All transient notifications share **one** toast: a top-center luxury toast styled with the `--dex-role-toast-*` tokens, which stays above open dialogs. Do not invent per-ROM toast positions.

| Kind | Use | Duration |
|---|---|---|
| `info` | Neutral notice | 3.6 s |
| `success` | Something finished, e.g. *SPOT updated.* | 3.6 s |
| `busy` | Work in progress | 3.6 s |
| `warn` | Something needs attention | 5.2 s |
| `error` | Something failed, in a plain sentence | 5.2 s |

Inside a ROM seated on Rosewood OS:

```js
window.RosewoodToast?.show("Saved", { kind: "success" });
document.dispatchEvent(new CustomEvent("rosewood:toast", { detail: { message: "Saved", kind: "success" } }));
window.RosewoodLog?.add("Opened notes.rosedoc"); // session log only, no toast
```

Toast messages are plain sentences. Never show raw errors, paths, or internal names.

**Host toast forwarding (locked Dec 27, 2026).** A ROM seated inside a Rosewood OS window forwards its toasts to the host with `postMessage`, so they land on Rosewood OS's unified top-center toast bus. A toast must not stay trapped inside the ROM iframe, and a hosted ROM must not also draw its own local toast. Every forwarded toast is logged to Mira Terminal.

```js
window.parent.postMessage({ type: "rosewood:toast", message: "Renamed", kind: "success", rom: "cc.sht", source: "roseCELL" }, "*");
```

**Mira Terminal history and icon (locked Dec 27, 2026).** Mira Terminal session logs are saved to disk as browsable history, so an earlier session can be looked back on. The Mira Terminal button and prompt use the custom SVG backwards-K glyph, not the corner arrow.

**Mira Terminal** (`ver. ʞ`) is the desk's terminal. It opens and closes with `~`, or `Ctrl+~` from inside a ROM, and from its dock icon. Its **Session log** toggle shows or hides a live, timestamped changelog of desk actions and toasts, so anything a ROM reports through the toast or log bridge becomes part of the session's story.

Commands include:

| Command | What it does |
|---|---|
| `help` | Lists the words that live here |
| `papers please` | What is in hand on the desk |
| `session` | This session's changelog |
| `session on` / `session off` | Show or hide the live session log |
| `dress up list` | Skins on this desk |
| `dress up <name>` | Wear that skin |
| `open rom list` | ROMs on this desk |
| `open rom <name>` | Open that ROM |
| `clear` | Wipe the terminal |
| `quit` | Close the terminal |

## 7. Keyboard shortcuts

Lean into keyboard shortcuts across ROMs. Everyday actions should be reachable without the pointer, and each ROM should be able to show its shortcut list in a Rosewood modal.

Conventions that already hold across the desk:

| Shortcut | Action |
|---|---|
| `~` / `Ctrl+~` | Open or close Mira Terminal (`Ctrl+~` from inside a ROM) |
| `Esc` | Close the open menu, popover, or dialog |
| `F2` | Rename |
| `Ctrl+S` | Save |

`fileCAB` shows its list with `?`:

| Action | Shortcut |
|---|---|
| Search | `Ctrl K` |
| Show or hide the rail | `Ctrl B` |
| Quick Edit | `E` |
| Save | `Ctrl S` |
| Pop onto desk | `P` |
| Rename | `F2` |
| New file or folder | `N` |
| Cabinet data | `I` |
| Copy path | `C` |
| Up one folder | `Alt ↑` |
| Back and forward | `Alt ←` `Alt →` |
| Previous or next item | `↑` `↓` |
| Close | `Esc` |
| Keyboard shortcuts | `?` |

`roseDOC` shows its list with `Ctrl+/`:

| Action | Shortcut |
|---|---|
| Bold, Italic, Code, Link | `Ctrl+B`, `Ctrl+I`, `Ctrl+E`, `Ctrl+K` |
| Heading 1, 2, 3 | `Ctrl+Alt+1` / `2` / `3` |
| Quote, List, Numbered list | `Ctrl+Shift+.`, `Ctrl+Shift+8`, `Ctrl+Shift+7` |
| Select the whole page | `Ctrl+Shift+A` |
| Save now | `Ctrl+S` |
| New doc, Open a `.rosedoc` | `Ctrl+Alt+N`, `Ctrl+O` |
| Search pages, Show or hide pages | `Ctrl+Shift+F`, `Ctrl+\` |
| Rename | `F2` |
| Decorate, Page details | `Ctrl+Alt+D`, `Ctrl+Alt+I` |
| Keyboard shortcuts | `Ctrl+/` |

Single-letter shortcuts must not fire while the person is typing in a text field. Show a shortcut beside its action in menus, and in the tooltip of icon buttons.

## 8. sideCAB selection

**Rosewood OS `sideCAB` Selection Rule (locked Dec 28, 2026).** Any ROM that selects or opens a `roseDOC`, or any item that has cabinet data (including `datBOX` cards and `.md` pages), must broadcast that selection to `sideCAB`, so `sideCAB` shows that item's cabinet data automatically. When the ROM leaves that item (a folder or bin, the deck root, another deck, or a deleted or moved item), it broadcasts a cleared selection so `sideCAB` does not keep showing the previous item's cabinet.

### The broadcast contract

The ROM never talks to `sideCAB` directly. It tells the desk host, and the host relays to the docked `sideCAB` and to a popped-out `sideCAB`.

1. **ROM to host.** A seated ROM uses the desk bridge that the host loads into it (`desk-embed.js`):

```js
// a roseDOC or cabinet-backed item is selected or opened
window.__DESK_EMBED.post("active", { path: "/absolute/path/to/field-notes.rosedoc" });

// the selection is cleared (nothing cabinet-backed is selected any more)
window.__DESK_EMBED.post("active", { path: "" });
```

The bridge sends `window.parent.postMessage({ desk: "cc.srf", t: "active", path, id }, deskOrigin)`. `path` is the absolute path on disk of the `.rosedoc` folder (or a file inside it) or of the loose `.md` page. An empty `path` means "nothing selected".

2. **Host relay.** The host accepts `t: "active"` only from its own seated ROM frames. It remembers the latest path for each window, including a cleared one. It forwards `{ desk: "cc.srf", t: "active", path }` to `sideCAB` only when the sending window is the front window. When another window comes to the front, the host sends that window's last announced selection, or its clear.

3. **`sideCAB`.** `sideCAB` accepts `{ desk: "cc.srf", t: "active", path }` only from its parent desk. With a path, it opens that item's cabinet. The path must sit under a File Cabinet connector. A `.rosedoc` folder, or anything inside it, opens as a `roseDOC`; a loose `.md` shows its "File it" prompt. With an empty path, `sideCAB` returns to its neutral prompt ("Open a file to see its cabinet."). A pinned `sideCAB` ignores both, and a clear is also ignored while `sideCAB` has unsaved cabinet edits.

### ROM duties

- Announce after every selection change, however it happened: a click, the keyboard, a wiki link or crate link, a deep link or host `open-path`, history back and forward, or an agent follow.
- Announce a clear when the selected item is no longer a `roseDOC` or cabinet-backed item.
- Do not re-send the same selection on routine refreshes, and do not send a clear on startup before the ROM has shown any cabinet item, so opening a ROM does not wipe what `sideCAB` shows.
- A ROM running outside the desk has no `__DESK_EMBED`; skip the broadcast quietly.

## 9. Color pickers use clrCAT

Any ROM that lets you pick a color uses the clrCAT (`cc.clr`) system for it. The picker offers every catalog the user has saved in clrCAT, so their own palettes are always one click away, alongside a free pick. A ROM never ships its own separate palette store. If clrCAT isn't installed, the picker still works with a plain color field and offers to install clrCAT from the Store. (Kitten, Dec 30, 2026, after noticing roseIMG's picker didn't show her clrCAT catalogs.)

## Interaction checklist

- [ ] Every opener is also a closer.
- [ ] Form toggles share one consistent style across a ROM, and forms open inline rather than in popovers.
- [ ] No disabled or unreachable controls are visible.
- [ ] Actions use the shared SVG icons.
- [ ] Right-click menus use 27px rows, 12px type, a 1px rim, and an icon per action; text fields keep spellcheck.
- [ ] No `title` attributes used as tooltips; no `alert`, `confirm`, or `prompt`.
- [ ] Toasts go through the standardized top-center toast; meaningful actions reach the session log.
- [ ] A hosted ROM forwards its toasts to the host toast bus with `postMessage`, and does not keep a second local toast.
- [ ] Mira Terminal session logs are saved to disk as browsable history, and the terminal button uses the backwards-K glyph.
- [ ] Everyday actions have keyboard shortcuts, and the shortcut list can be shown.
- [ ] Selecting or opening a `roseDOC` or cabinet-backed item broadcasts `{ desk: "cc.srf", t: "active", path }` to the desk, and leaving it broadcasts an empty `path`, so `sideCAB` follows the selection.
- [ ] Any color picker uses clrCAT and lists every saved clrCAT catalog.
