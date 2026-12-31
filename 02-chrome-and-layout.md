# 02 · Chrome and layout

## Option 1: Cartridge Menu + Clean Canvas

Every Rosewood OS ROM shares one serene, spacious layout. It replaces the older habit of stacking developer toolbars above the work: a row of mystery icons, a separate breadcrumb bar, and a row of document buttons. Those bars competed with the document and made a calm tool feel like a control panel.

Option 1 has three parts:

1. **One top bar**, owned by Rosewood OS.
2. **A calm left rail**, for places and search, when the ROM has places to go.
3. **A spacious canvas**, where the work lives.

## The single top bar

The top bar (`.rw-win-bar`, 42–44px tall) belongs to Rosewood OS.

- **Left:** the ROM's Atari cartridge icon (`.rw-cart-btn`, 30×30px), then the ROM's official Alice Case application name — optionally followed by a middot (`·`) and the active file or item name when one is open (for example, `roseIMG · Sunny hills`, `roseCELL · Harbor Ledger`, `sideCAB · field-notes`). **Never drop or replace the application name** with only the file name.
- **Right:** the centered window controls, drawn as inline SVG: minimize, maximize, close.
- **Top edge:** an optional 2px horizon beam (`--dex-role-win-beam`), teal fading into brass.

A ROM must not add its own header, toolbar, or breadcrumb bar beneath it when hosted. The host sets `html[data-rosewood-hosted="true"]`, and any `[data-rw-standalone-header]` inside the ROM is hidden.

The bar never shows a path, a host name, a "live" label, or a version hash.

## The cartridge menu

Clicking the cartridge icon opens a compact menu (`[data-dsc-role="menu"]`) with three items:

| Item | What it does |
|---|---|
| **Dress-up… ▸** | Opens a cascading picker for this ROM only: **✓ Follow Rosewood OS**, then each installed `.dsc` pack with a swatch dot. The choice is remembered per ROM and never changes the desk's own skin. |
| **Open Help booklet** | Opens this ROM's Help booklet. Shown only when the ROM has one. |
| **Restart ROM** | Reloads this ROM. |

The menu replaces older clutter: skin chips, broken host items, and duplicate Reload and Exit entries. Keep it to these three items.

## The calm left rail

The rail (`.rw-rail`, 230–250px wide) is for places, not actions.

- **Compact search** (`.rw-rail-search`, a 34px pill) at the top, with one quiet rail-collapse icon beside it. Search expands in place inside the rail, with a scope selector (for example **All places ▾**) and instant results.
- **Places** (`.rw-place-list`): an open list of places and connectors, such as **My Files**, **Help**, and **datBOX**, plus any connectors the person has added. Places can expand into a folder and file tree.
- **A quiet footer action**, such as **Manage connections** in `fileCAB`, or **+ New doc** in a document ROM.

The rail collapses cleanly, leaving the canvas the full width. The control that collapses it must expand it again (toggle symmetry).

**Collapsed Sidebar Rail Rule (locked Dec 27, 2026).** When a ROM's sidebar is collapsed, the collapse/expand toggle stays anchored in the exact same position where the person clicked to close it. It must not jump to a different spot. The collapsed state must leave a clear, posh collapsed rail strip, so the rail is still visible and easy to reopen. A lone toggle floating in empty space, or a rail that slides fully off-screen, does not meet this rule. On a narrow window the open rail may appear as a slide-over, but the toggle still stays in that same anchored spot and the collapsed strip stays visible.

Call the person's default folder **My Files**. Never call it "Rosewood".

## The spacious canvas

The canvas (`.rw-canvas`) is the reading and editing area, with generous padding (about 36–48px).

Its header is frameless (`.rw-canvas-head`):

- A quiet, clickable **whisper crumb** (`.rw-crumb`) above the title, in plain muted text, shown only when nested (for example `Help / Rosewood OS`). It has no background bar and no border.
- A confident **title**.
- On the right, **one primary action** (`.rw-btn-primary`) and **one quiet overflow button** (`.rw-overflow-btn`, `⋯`).

The primary action is used sparingly: one per view. It is `Edit` on a document being previewed, `Save` or `Done` while editing, and `+ New` on a folder. It is painted with the `--dex-role-cta-*` tokens in [03](03-mira-dsc-and-visual-bar.md).

## Signature actions stay on the canvas

The `⋯` menu is for rare secondary utilities. It is not a drawer for the things a ROM is for.

**Anti-hamburger-cramming rule:** hiding a ROM's core, defining actions inside a `⋯` overflow menu is just the mirror image of button salad. Keep each ROM's signature everyday actions visible right on the canvas.

Likewise, avoid rows of text buttons that compete with the document. Use the shared SVG action icons ([05](05-action-icons.md)): quiet, simple icon buttons in the same line language as the Start Menu, with only the primary action accented.

| ROM | Visible on the canvas | In the rail | In `⋯` |
|---|---|---|---|
| `fileCAB` | **Edit** (the primary action; **Done** while editing), **Pop**, **Rename**, and **Convert to Rose** when the open file is not yet a Rose format | **Manage connections** | Rare utilities such as **Copy path** and place management |
| `roseDOC` | **Decorate** (the primary action) and its formatting marks | Pages, search, Last opened, Pinned | Rare utilities such as **Export Markdown** |

Ask of every action: is this something people do every day in this ROM? If yes, it belongs on the canvas, as an icon or as the primary button. If it is rare, it may live in `⋯`.

## Semantic class contract

| Class or attribute | Role |
|---|---|
| `html[data-rosewood-hosted="true"]` | Hosted mode. Hides the ROM's standalone header. |
| `.rw-win-bar` | The single top bar. Uses `--dex-role-bar`, `--dex-role-bar-ink`, `--dex-role-bar-edge`, and optionally `--dex-role-win-beam`. |
| `.rw-cart-btn` | The cartridge icon button. Uses the theme-aware cartridge art, `assets/icons/dark/<rom>_64.png` or `assets/icons/light/<rom>_64.png`. |
| `[data-dsc-role="menu"]` | Menus, including the cartridge menu and the `⋯` menu. |
| `.rw-body` | The two-column layout: `grid-template-columns: var(--rw-rail-w, 248px) 1fr`. Collapses to `1fr` when `.is-rail-shut`. |
| `.rw-rail` | The left rail. Uses `--dex-role-panel` and a whisper `--dex-role-edge-soft` divider. |
| `.rw-rail-search` | The compact search pill. |
| `.rw-place-list` / `.rw-place` | The places and connectors list. |
| `.rw-canvas` | The main area. Uses `--dex-role-app`. |
| `.rw-canvas-head` | The frameless in-canvas header. |
| `.rw-crumb` | The plain muted path crumb. |
| `.rw-btn-primary` | The single primary action. |
| `.rw-overflow-btn` | The quiet `⋯` trigger. |

## Themed scrollbars (strict, Dec 30, 2026)

Every scrollbar in every ROM is themed to the active Rosewood skin, in Obsidian and Alabaster: track, thumb, and hover state, using skin tokens (`::-webkit-scrollbar` plus `scrollbar-color` and `scrollbar-width`). A default OS scrollbar anywhere, including inside panels, textareas, and popped windows, is a release blocker. (Kitten, after spotting an unthemed scrollbar in roseDIARY.)

## Adoption checklist

- [ ] Exactly one top bar, owned by Rosewood OS.
- [ ] Title bar always leads with the ROM's official Alice Case app name (`AppName` or `AppName · FileName`), never only the file name.
- [ ] The cartridge icon opens Dress-up…, Open Help booklet (when present), and Restart ROM.
- [ ] Search lives in the rail and expands in place.
- [ ] A collapsed sidebar keeps its toggle in the same spot and leaves a visible collapsed rail strip.
- [ ] The default place is labeled **My Files**.
- [ ] The crumb is plain muted text, shown only when nested.
- [ ] One primary action per view, drawn with `--dex-role-cta-*`.
- [ ] Signature everyday actions are visible on the canvas; `⋯` holds only rare utilities.
- [ ] No colors are hardcoded in the ROM's stylesheet.
- [ ] The same structure is used across ROMs, so moving between `fileCAB`, `roseDOC`, and `datBOX` feels like staying in one place.
## Borderless Ghost Icons & Quiet Secondary Controls (Locked Dec 27, 2026)

- **Top-bar and secondary toolbar controls must be quiet borderless ghost icons at rest.** Do not wrap secondary utility controls (`Pin`, `⋯`, `?`, alignment, color fill, sort) in chunky pill borders, high-contrast outlines, or heavy boxes. At rest they sit cleanly on the bar surface with zero border and reveal a subtle surface fill only on hover or when active/open.
- **Use Rosewood monochrome SVG icons instead of words** wherever a standard icon exists (for example, a monochrome pushpin SVG for `Pin` with a custom Rosewood tooltip, rather than a text button reading `Pin`, and a monochrome fill-droplet SVG rather than a rainbow color wheel).
- **No filler sidebars.** Only include a left rail when it serves real primary navigation or houses the ROM's core search/filter workflow (as in `fileCAB` or `fileFIND`). Never invent a left rail filled with explainer paragraphs, walls of pills, and empty vertical space.
- **Rare utilities belong in `⋯`, never permanently on canvas.** Low-frequency utilities such as `Open by path…` live inside the `⋯` overflow menu (opening a custom Rosewood modal when selected) rather than taking up a permanent footer or header row.
