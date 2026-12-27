# 03 · Mira DSC and the visual bar

## The luxury default, and skins that go wild

Rosewood OS ships with two built-in skins:

| Skin | Code | Pack | Scheme |
|---|---|---|---|
| **Orbital Obsidian** | `cc.dex` | `DEX_DARK.dsc` | Dark |
| **Solar Alabaster** | `cc.dxl` | `DEX_LIGHT.dsc` | Light |

These defaults are a luxury-brand operating system: deep orbital obsidian with brushed antique brass and horizon teal, or warm alabaster paper with muted antique bronze. They are glamorous, effortless, and tactile.

Community **`.dsc`** skin packs can go wild. A `.dsc` is a folder of CSS that dresses the desk and the ROMs: tokens, shared shell rules, and optional per-ROM rules. Because ROMs and the desk read the same semantic tokens, one pack styles Rosewood OS and every ROM coherently, while a per-ROM **Dress-up…** override can still dress a single ROM differently.

Mira DSC follows a CSS Zen Garden idea: the ROM keeps clean, real, semantic markup and full native function underneath, and the skin transforms how it looks. A ROM that hardcodes colors breaks that promise for every skin.

## Rules for color

1. Read `--dex-role-*` tokens. Do not hardcode colors in a ROM's stylesheet.
2. Provide fallbacks, so a ROM still looks right on its own and in packs that do not define every token: `var(--dex-role-cta-bg, var(--dex-role-btn-primary))`.
3. Use cartridge art that matches the scheme: `assets/icons/dark/<rom>_64.png` on dark skins, `assets/icons/light/<rom>_64.png` on light skins.

## Surfaces, bars, and structure

Values below are read from the built-in skin token files.

| Token | Orbital Obsidian (`cc.dex`) | Solar Alabaster (`cc.dxl`) | Used for |
|---|---|---|---|
| `--dex-role-bar` | `#13161D` | `#F2EDE2` | The single top bar |
| `--dex-role-bar-ink` | `#EFECE4` | `#16191F` | Title and controls in the top bar |
| `--dex-role-bar-edge` | `rgba(255, 255, 255, 0.07)` | `rgba(110, 94, 70, 0.16)` | Top bar edge |
| `--dex-role-win-beam` | `linear-gradient(90deg, #2B8F96, #DFB460)` | `linear-gradient(90deg, #237C82, #9E7830)` | The 2px horizon beam |
| `--dex-role-panel` | `#11141B` | `#F4F0E6` | The left rail |
| `--dex-role-app` | `#0E1015` | `#FAF7F0` | The canvas |
| `--dex-role-field` | `#0B0D13` | `#FFFFFF` | Search and text fields |
| `--dex-role-field-edge` | `rgba(255, 255, 255, 0.09)` | `rgba(110, 94, 70, 0.20)` | Field edge |
| `--dex-role-edge-soft` | `rgba(255, 255, 255, 0.07)` | `rgba(110, 94, 70, 0.15)` | Whisper dividers |
| `--dex-role-edge-w` | `1px` | `1px` | Edge width |
| `--dex-role-radius` | `12px` | `12px` | Windows |
| `--dex-role-radius-ctrl` | `9px` | `9px` | Controls |
| `--dex-role-desk` | `#06090E` | `#ECEEF0` | The desk behind windows |

## Buttons, selection, and menus

| Token | Orbital Obsidian (`cc.dex`) | Solar Alabaster (`cc.dxl`) | Used for |
|---|---|---|---|
| `--dex-role-btn` | `#161922` | `#FFFFFF` | Quiet buttons, including `⋯` |
| `--dex-role-btn-ink` | `#EFECE4` | `#16191F` | Quiet button label |
| `--dex-role-btn-edge` | `rgba(255, 255, 255, 0.11)` | `rgba(110, 94, 70, 0.22)` | Quiet button edge |
| `--dex-role-btn-hover` | `#1E2330` | `#F2EDE2` | Quiet button hover |
| `--dex-role-select` | `rgba(223, 180, 96, 0.13)` | `rgba(158, 120, 48, 0.13)` | Selected place, row, or toggle |
| `--dex-role-select-ink` | `#EFECE4` | `#16191F` | Selected label |
| `--dex-role-menu` | `#161A24` | `#FAF7F0` | Menus |
| `--dex-role-menu-ink` | `#EFECE4` | `#16191F` | Menu label |
| `--dex-role-menu-edge` | `rgba(255, 255, 255, 0.11)` | `rgba(110, 94, 70, 0.20)` | Menu edge |
| `--dex-role-menu-hover` | `rgba(223, 180, 96, 0.13)` | `rgba(158, 120, 48, 0.11)` | Menu row hover |
| `--dex-role-menu-sep` | `rgba(255, 255, 255, 0.08)` | `rgba(110, 94, 70, 0.14)` | Menu separator |

## The primary action: `--dex-role-cta-*`

The primary button must clearly stand out, but quietly. Loud, bright, solid yellow slabs feel harsh against the soft luxury of Orbital Obsidian and Solar Alabaster. **Bright yellow primary buttons are not allowed** in Rosewood OS or its ROMs.

- **Orbital Obsidian** uses **smoked brushed antique-brass glass**: a translucent warm brass wash over the surface behind it, a fine brass rim, and a whisper of light along the top edge.
- **Solar Alabaster** uses **muted antique bronze** with a parchment label.

This set applies to the Store, to `fileCAB`'s **+ New**, and to the primary action of every ROM.

| Token | Orbital Obsidian (`cc.dex`) | Solar Alabaster (`cc.dxl`) |
|---|---|---|
| `--dex-role-cta-bg` | `linear-gradient(180deg, rgba(201, 165, 102, 0.34) 0%, rgba(164, 130, 74, 0.22) 100%)` | `linear-gradient(180deg, #7C6238 0%, #6F5732 100%)` |
| `--dex-role-cta-bg-hover` | `linear-gradient(180deg, rgba(201, 165, 102, 0.44) 0%, rgba(164, 130, 74, 0.30) 100%)` | `linear-gradient(180deg, #735A34 0%, #664E2C 100%)` |
| `--dex-role-cta-border` | `rgba(220, 184, 118, 0.56)` | `rgba(74, 56, 28, 0.55)` |
| `--dex-role-cta-ink` | `#F5E6C8` | `#FAF6EE` |
| `--dex-role-cta-inset` | `inset 0 1px 0 rgba(255, 236, 196, 0.18)` | `inset 0 1px 0 rgba(255, 244, 220, 0.24)` |

```css
.rw-btn-primary {
  background: var(--dex-role-cta-bg);
  color: var(--dex-role-cta-ink);
  border: 1px solid var(--dex-role-cta-border);
  box-shadow: var(--dex-role-cta-inset);
}
.rw-btn-primary:hover {
  background: var(--dex-role-cta-bg-hover);
}
```

Count badges, such as the Store's Updates badge, use the same set: `--dex-role-cta-bg`, `--dex-role-cta-ink`, and `box-shadow: inset 0 0 0 1px var(--dex-role-cta-border), var(--dex-role-cta-inset)`.

**Contrast.** The label colors meet WCAG AA for small semibold labels:

| Pair | Ratio |
|---|---|
| Obsidian ink `#F5E6C8` on the glass over a card (`#13161E`) | 7.42:1 at the top stop, 10.94:1 at the bottom |
| Obsidian ink on the glass over the canvas (`#0E1015`) | 7.89:1 / 11.66:1 |
| Alabaster ink `#FAF6EE` on `#7C6238` | 5.32:1 |
| Alabaster ink `#FAF6EE` on `#6F5732` | 6.31:1 |

**Hierarchy, strongest to quietest:**

1. **Primary**: brass glass in Obsidian, bronze in Alabaster, with a champagne or parchment label and a crisp rim.
2. **Secondary tinted action**, such as **Update** on a Store row: soft brass tint, brass hairline, brass-colored label.
3. **Quiet bordered action**, such as **Open**: neutral surface, neutral hairline, neutral label.

The older `--dex-role-btn-primary` (`#DFB460` in Obsidian) and `--dex-role-btn-primary-ink` tokens remain in the skins only as fallbacks. Primary actions read `--dex-role-cta-*`.

## Toasts, tooltips, and Mira Terminal

| Token | Orbital Obsidian (`cc.dex`) | Solar Alabaster (`cc.dxl`) | Used for |
|---|---|---|---|
| `--dex-role-toast` | `#161A24` | `#FAF7F0` | Toast surface |
| `--dex-role-toast-ink` | `#EFECE4` | `#16191F` | Toast text |
| `--dex-role-toast-edge` | `rgba(223, 185, 119, 0.34)` | `rgba(124, 98, 56, 0.32)` | Toast rim, and the terminal rim |
| `--dex-role-toast-shadow` | `0 16px 40px rgba(0, 0, 0, 0.6)` | `0 14px 34px rgba(30, 26, 18, 0.16)` | Toast shadow |
| `--dex-role-tip` | `#161A24` | `#FAF7F0` | Tooltip surface |
| `--dex-role-tip-ink` | `#EFECE4` | `#16191F` | Tooltip text |
| `--dex-role-tip-edge` | `rgba(223, 185, 119, 0.34)` | `rgba(124, 98, 56, 0.32)` | Tooltip rim |
| `--dex-role-term` | `#0B0D13` | `#FAF7F0` | Mira Terminal surface |
| `--dex-role-term-ink` | `#EFECE4` | `#16191F` | Mira Terminal text |
| `--dex-role-term-accent` | `#E4C17D` | `#7C6238` | Terminal prompt, accents, and caret |

Packs that do not define these fall back through the shared base: toasts and tooltips fall back to the menu surface, ink, and edge, and the terminal falls back to the app surface, the main ink, and the skin accent.

## The signature rose

**Convert to Rose** is the one signature action that earns attention through color rather than size. It uses a dusty-rose stroke with a soft tinted wash and a hairline edge.

| Token | Orbital Obsidian | Solar Alabaster |
|---|---|---|
| `--dex-role-rose` | `#E2A39A` dusty rose | `#A8565F` dried rose |

Packs that do not define `--dex-role-rose` fall back to `--dex-accent`, so every skin still gets a coherent, theme-colored signature button.

## Writing a `.dsc` pack

A pack is a folder named `<NAME>.dsc` containing:

```
MY_SKIN.dsc/
  dsc.manifest     code, name, label, version, scheme, preview colors
  tokens.css       the --dex-* and --dex-role-* values
  roms/            optional per-ROM dressing, e.g. roms/_all.css
  fonts/           optional bundled fonts, with their licenses
```

Define the role tokens in this chapter, including the `--dex-role-cta-*`, `--dex-role-toast-*`, `--dex-role-tip-*`, and `--dex-role-term-*` sets, and your pack will dress the desk, the Store, menus, toasts, tooltips, the terminal, and every ROM that follows this handbook.

## Cabinet House Color Contract

Every Mira DSC (`.dsc`) skin **must** define consistent tokens for the five Rosewood cabinet houses (`IO`, `CU`, `AB`, `DX`, `TPS`). Skins are free to tone, desaturate, deepen, or warm each color so it harmonizes with the skin's environment (dark glass, pale paper, retro themes, etc.), **but every house must stay strictly inside its canonical hue family** so cabinet meaning never drifts between skins:

| House | Role | Canonical Hue Family | Reference Base |
| --- | --- | --- | --- |
| `IO` | Librarian (facts, plain metadata) | **Green** | `#3D6B48` |
| `CU` | Gamemaker (links, threads, story wiring) | **Amber / Gold** | `#C9892D` |
| `AB` | Detective (rumors, clues, mysteries, discrepancies) | **Red** | `#C4202A` |
| `DX` | Developer (properties, grammar, technical state) | **Cyan / Teal** | `#55FFFF` (toned deeper on light skins for readability) |
| `TPS` | Stamps (timestamps, recurrences) | **Neutral Slate / Silver** | `#9AA0AB` (rides the skin's neutral ink/border/fill) |

Rules for every `.dsc` skin and cabinet-aware ROM (`sideCAB`, `datBOX`, and future cabinet ROMs):
- Never reassign a house to a different hue family (e.g. `AB` is always red; `IO` is always green).
- Tone each house's ink, border, and subtle pill/strip fill for the active skin so every label, chip, and badge meets **WCAG AA (`>= 4.5:1`)** text contrast in both dark and light skins (for example, deepening bright cyan `DX` and warm gold `CU` into readable teal and antique bronze on Solar Alabaster).
