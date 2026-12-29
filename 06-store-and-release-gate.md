# 06 · Store and release gate

## The Rosewood Store

The Rosewood Store is treated like a real app store, in the spirit of the App Store or the Microsoft Store, not like a page of developer notes. It is a place to discover beautiful tools, understand why you want one, and keep them up to date with one click.

### Window and layout

- **One top bar**, following Option 1: the Store bag glyph in a small brass-tinted cartridge frame, the title **Rosewood Store**, and the standard window controls. No path, host, "live" label, or version hash.
- **Left rail:** a `Search ROMs…` pill; **Discover**, **Installed** (with a quiet count), and **Updates** (with an antique-brass badge showing how many updates are waiting); and a footer with the Rosewood OS emblem and a plain status, `Update ready` or `Up to date`.
- **Canvas:** generous padding, confident page titles, a small brass eyebrow, and editorial pitches in italic.

### Discover

- A header: the eyebrow `ROSEWOOD STORE`, the title **Discover**, and the subtitle *Small, beautiful tools for your desk.*
- Category pills from the Start Menu shelves: All, Core OS, Rose Suite, Planning & Vaults, Media & Skins, Studios, Toys & Games, Research.
- A **featured** banner with the cartridge, the shelf, the name, an italic pitch, one primary action, a `See what's new →` link, and a real screenshot. Padding above and below the content is balanced.
- **The collection:** visual cards in a grid. Each card shows the cartridge, the name, a quiet shelf label, a one-line human pitch, and one action: **Get**, **Open**, or **Update**. Each card opens the ROM's product page.

### Product pages

Every ROM has a full, clickable product page:

- A breadcrumb back to Discover and the shelf.
- The cartridge, the Alice Case name, an italic tagline, and a meta line such as `Media & Skins · Version 0.2.1 · Update available`.
- The primary action (**Get**, **Update**, or **Open**), a bordered **Open** beside it when installed, and `⋯` for rare actions such as **Uninstall**.
- A **gallery** of real screenshots, shown in the skin that matches the desk.
- **About this ROM:** a short, human "why you want this" pitch and a few checked highlights.
- **What's new:** plain-English bullets for the current version.

### Updates

A dedicated **Updates** tab, with a badge count on the tab and on the dock's Store button.

1. **Order:** the Rosewood OS card (only if a system update is ready), then **ROM updates**, then **Up to date**.
2. **Badge** = ROM updates, plus one if a Rosewood OS update is ready. Hidden at zero.
3. **Nothing pending:** the header reads *Everything is up to date*, and **Update all** is hidden.
4. **Update all** updates Rosewood OS and every pending ROM, then restarts once. It is hidden when fewer than two updates are pending.
5. **Check again** re-checks quietly and shows *Checked just now* for a moment.
6. **One click** per update: **Update**, **Update all**, or **Update & restart**, with the note *Your ROMs and files stay as they are.*
7. **Paused:** if a system update cannot proceed because of local changes, the card shows a quiet note asking the person to back up first, with **Back up first** and **Not now**. It never shows version-control text.
8. **Progress:** the button reads *Updating…*, then the row moves to Up to date. The toast is plain: *SPOT updated.*

Updates are always the person's choice. A new release is published and announced as ready; it is never pulled or restarted remotely while someone is using the desk.

### Words and metadata

| Show | Never show |
|---|---|
| The Alice Case display name | Internal ids and folder names |
| A curated one-line pitch that says why you want it | Raw catalog descriptions full of internal terms |
| `Version 0.2.1` on product pages and update rows | Commit hashes, commit lists, git state, `installed x · latest y` |
| Plain-English What's new bullets, or *Improvements and fixes.* | Raw changelogs |
| **Check again**, **Update & restart** | Developer buttons such as `LAN check`, `Reload page`, `Load cart`, `Dev folder` |
| Plain failure sentences, e.g. *Couldn't update SPOT right now. Please try again in a moment.* | Raw error strings, file paths, `.rom package` |

### Buttons in the Store

1. **Primary** (**Get**, **Update**, **Update all**, **Update & restart**): the `--dex-role-cta-*` brass glass or antique bronze. Never a bright yellow slab.
2. **Secondary** row or card **Update**: soft brass tint, brass hairline, brass-colored label.
3. **Open**: neutral surface, neutral hairline, neutral label.

One filled primary button per view header. Cards may each carry their own action.

### Listing a ROM

A ROM is added to the official Store catalog only with explicit sign-off on both the ROM itself and its official display name, under the Alice Case convention. Until then, a ROM can still be shared and installed as a `.rom` cartridge.

## The hard UI release gate

No ROM interface change ships on the strength of backend, DOM, or text checks alone. A page can pass every automated assertion and still have lost a feature, clipped a menu, or broken a layout. Every UI change must pass both parts of this gate before release.

### 1. Feature-preservation audit

Compare the new version against the previous version, feature by feature.

- List every feature, control, menu item, shortcut, and view in the previous version.
- Find each one in the new version, and note where it moved.
- Confirm that mental models survive: where things live, what they are called, and how they are reached.
- Any removal must be intentional and agreed, never silent.

Record the audit as a short table: feature, where it was, where it is now, status.

### 2. Live screenshot verification

Capture live screenshots, for example with Playwright, of **every interactive state**, in **both Orbital Obsidian and Solar Alabaster**:

- The default window at its default size.
- Menus open: the cartridge menu, the Dress-up cascade, the `⋯` menu, and right-click menus.
- Popovers, dialogs, tooltips, and toasts.
- The rail collapsed and expanded, with trees expanded.
- Search expanded, with results.
- Editing states, empty states, and error states.
- Padding, edges, and corners: nothing clipped, nothing colliding.

Look at the screenshots. Check them against the previous version's screenshots. Only then is the change ready to be shown and released.

### Release gate checklist

- [ ] Feature-preservation audit completed against the previous version.
- [ ] Automated tests pass.
- [ ] Live screenshots of every interactive state, in Orbital Obsidian and Solar Alabaster, reviewed visually.
- [ ] The quick checklist in the [README](README.md) passes.
- [ ] The release notes are written in plain English.
- [ ] Drive manual: the ROM ships `DRIVE.md` to the [Drive it with Grok](00-drive-it-with-grok.md) standard, its commands match the CLI's `--help`, and Proof has driven it through the Drive manual release gate on scratch data.
- [ ] The version follows the maturity rule: `v0.x.x` while early, `v1.0.0` only for a tested, posh release.
## Mandatory HIG-First & Proof-First Gate (Locked Dec 27, 2026)

1. **Read the HIG before writing code.** Every ROM build or UI polish pass must read `meandgrok/rosewood-hig` (`/workspace/rosewood-hig/`) first and verify every interactive element against it.
2. **Real docked verification for dockable ROMs.** Any ROM that docks inside Rosewood OS (such as `sideCAB`) must be visually verified *actually docked inside a local scratch Rosewood OS instance* (never only via a simulated hidden header), confirming zero double-chrome, zero overlap, and clean upper-rail alignment.
3. **Proof gates against the HIG *before* Kitten reviews.** Send every candidate ROM build through `@proof · ROM tester` with an explicit HIG audit (title bar rule, borderless ghost controls, zero chunky button rows, zero pill overflows, contrast >= 4.5:1 in Orbital Obsidian & Solar Alabaster, zero dropped features) *before* presenting it to Kitten for final sign-off.
