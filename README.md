# Rosewood OS Human Interface Guidelines

**Version 1.0** · The ROM Builder Handbook for Rosewood OS and Pocket ROMs

Rosewood OS is a small, luxurious operating surface for **Pocket ROMs**: compact local tools that open as windows on an infinite desk. Out of the box it wears one of two built-in skins, **Orbital Obsidian** (dark) and **Solar Alabaster** (light), and it is meant to feel like a luxury-brand operating system: glamorous, effortless, and tactile, with everything you need right at hand.

This handbook is the shared design language for that desk. It explains how the Rosewood OS host works, how to build a Pocket ROM that belongs on it, and the interface rules that make every ROM feel like part of the same posh system. Read it the way you would read a classic platform Human Interface Guidelines: as the standard your ROM is measured against, and as a set of decisions already made so you can spend your care on what your ROM is for.

> **Core principle: [Drive it with Grok](00-drive-it-with-grok.md).** Drive it with Grok sits at the very top of Rosewood (locked December 28, 2026). The host surface itself must be drivable by Grok, and every ROM ships an AIDM-style Drive it with Grok manual. Read that chapter first.

## Contents

| Chapter | What it covers |
|---|---|
| [00 · Drive it with Grok](00-drive-it-with-grok.md) | **Core principle.** The drivable host surface, and the Drive it with Grok manual every ROM ships: packaging, required sections, shared behavior, the command contract, and the Drive manual release gate. |
| [01 · Host and ROM architecture](01-host-and-rom-architecture.md) | The desk host, the portable Model 2 folders, Alice Case naming, the Start Menu shelves, one repo per ROM, `.rom` releases, version maturity, and how to build and test a Pocket ROM. |
| [02 · Chrome and layout](02-chrome-and-layout.md) | Option 1: Cartridge Menu + Clean Canvas. One top bar, the cartridge menu, the calm left rail, the spacious canvas, and the anti-hamburger-cramming rule. |
| [03 · Mira DSC and the visual bar](03-mira-dsc-and-visual-bar.md) | The luxury default skins versus community `.dsc` packs, and the locked Mira DSC token reference, including the quiet brass and bronze primary button. |
| [04 · Interaction and components](04-interaction-and-components.md) | Toggle symmetry, hidden unavailable actions, shared icons, right-click menus, custom tooltips and dialogs, standardized toasts, Mira Terminal, keyboard shortcuts, and the `sideCAB` selection broadcast. |
| [05 · Action icons](05-action-icons.md) | The shared Rosewood OS SVG action-icon kit, with the sprite in [`assets/rosewood-action-icons-sprite.svg`](assets/rosewood-action-icons-sprite.svg). |
| [06 · Store and release gate](06-store-and-release-gate.md) | The Rosewood Store standard, and the hard UI release gate every interface change must pass. |

## Quick checklist for ROM makers

Before you call a ROM ready for Rosewood OS, walk this list:

- [ ] **Drive it with Grok.** The ROM ships `DRIVE.md` at its root to the standard in [00 · Drive it with Grok](00-drive-it-with-grok.md), and its README links to it.
- [ ] **Name.** The display name is Alice Case (`lowerUPPER`), for example `fileCAB`, `roseDOC`, `datBOX`, `callSPOT`.
- [ ] **One top bar.** The window has a single top bar owned by Rosewood OS: the ROM's cartridge icon, its title, and the window controls. No stacked toolbars, breadcrumb bars, or button bars underneath.
- [ ] **Cartridge menu.** Clicking the cartridge icon opens **Dress-up…**, **Open Help booklet** (only when a booklet exists), and **Restart ROM**.
- [ ] **Calm left rail.** Places and connectors, plus a compact search. The rail collapses, and the button that collapses it expands it again. When it is collapsed, the toggle stays in the same spot and a slim collapsed rail strip stays visible.
- [ ] **Spacious canvas.** One primary action, drawn with the `--dex-role-cta-*` tokens, and one quiet `⋯` menu for rare utilities. Signature everyday actions stay visible on the canvas.
- [ ] **Tokens, not hardcoded colors.** Every surface, edge, and ink reads a Mira DSC `--dex-role-*` token, so one `.dsc` dresses the desk and every ROM.
- [ ] **No bright yellow slabs.** Primary buttons are smoked antique-brass glass in Orbital Obsidian and muted antique bronze in Solar Alabaster.
- [ ] **Toggle symmetry.** Anything a button opens, the same button closes.
- [ ] **No dead controls.** An action that cannot be completed right now is hidden, not shown disabled.
- [ ] **Shared icons.** Actions use the shared SVG action-icon vocabulary, including beside labels in right-click menus.
- [ ] **Right-click menus.** 27px rows, 12px type, a crisp 1px rim, an icon beside every action, and spellcheck suggestions in text fields.
- [ ] **No native chrome.** No browser `title` tooltips and no `alert`, `confirm`, or `prompt` dialogs. Use `data-tip` and the Rosewood modal.
- [ ] **Toasts.** Transient messages go through the standardized top-center toast, and meaningful actions are recorded in the session log. A hosted ROM forwards its toasts to that host bus with `postMessage`. Mira Terminal session logs are saved to disk as browsable history, and the terminal button uses the backwards-K glyph.
- [ ] **`sideCAB` selection.** Selecting or opening a `roseDOC` or cabinet-backed item (including in `datBOX`) broadcasts it to `sideCAB` through the desk, and clearing the selection clears `sideCAB`.
- [ ] **Keyboard.** Everyday actions have shortcuts, and the ROM can show its shortcut list.
- [ ] **Your files stay yours.** User documents live in `my-files/`; a ROM's files live in `.mypi/<ROM name>/`, and its caches and settings live in `app-data/<rom>/`. Updates replace code, never data.
- [ ] **One shared folder list.** A ROM with files keeps them in `.mypi/<ROM name>/`, which is registered automatically, so it appears in `fileCAB` and is searchable in `fileFIND` with no setup.
- [ ] **Release gate.** Audit the change against the previous version so no feature or mental model is silently dropped, then verify every interactive state with live screenshots in both Orbital Obsidian and Solar Alabaster.

## How to reference this handbook

Link to the repository, or to a chapter:

- Repository: `https://github.com/meandgrok/rosewood-hig`
- A chapter, for example: `https://github.com/meandgrok/rosewood-hig/blob/main/02-chrome-and-layout.md`
- The icon sprite: `https://github.com/meandgrok/rosewood-hig/blob/main/assets/rosewood-action-icons-sprite.svg`

When you cite a rule in a pull request, a review, or a skin pack, name the chapter and the rule, for example "rosewood-hig 04, Toggle symmetry". Copy the sprite into your ROM rather than hot-linking it, so the ROM keeps working offline.

Rosewood OS itself, with the desk host, the built-in skins, and the Store catalog, lives at [meandgrok/rom-deck-surface](https://github.com/meandgrok/rom-deck-surface). The wider Pocket ROM collection is at [github.com/meandgrok](https://github.com/meandgrok).

## A note on community skins

The defaults are posh on purpose. Community `.dsc` skin packs are free to go wild: a Windows 3.1 homage, a phosphor terminal, a detective's log book. A ROM that reads only Mira DSC role tokens will follow all of them without a line of extra code. That is the bargain this handbook asks of you: keep the structure semantic and the colors in tokens, and every skin, including the luxurious defaults, can dress your ROM properly.
