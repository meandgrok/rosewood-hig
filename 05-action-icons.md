# 05 · Action icons

The shared Rosewood OS SVG action-icon kit, version 1. The sprite is [`assets/rosewood-action-icons-sprite.svg`](assets/rosewood-action-icons-sprite.svg).

One icon vocabulary across every ROM lets people learn an action once. The icons are quiet line drawings in the same language as the Start Menu icons (Store, Skins, Settings, Reload), so they sit beside a document without competing with it.

## The icons

| Icon | Symbol id | Meaning |
|---|---|---|
| Convert to Rose | `rw-ic-convert-to-rose` | **Signature.** Converts the open file to a native Rose format: `.md` / `.markdown` to `roseDOC`, a picture to a Rose image, a sheet to a Rose sheet. Shown only while the file is not yet a Rose format. Tooltip: **Convert to Rose document** (or **Convert to Rose image**). |
| Pop | `rw-ic-pop` | Lifts the file onto the Rosewood OS desk as a floating, pinnable sheet. Tooltip: **Pop onto desk**. |
| Edit | `rw-ic-edit` | A quiet pencil, for icon-only edit affordances in lists and rows. Where the primary action is Edit, the button keeps the word **Edit**. |
| Save / Done | `rw-ic-save` | A check. The editing state of Edit, shown inside the primary action as **✓ Done**, and used to confirm an inline rename. |
| Rename | `rw-ic-rename` | A label frame with a text cursor between two text dashes: "edit the name", distinct from the pencil. |
| Copy path | `rw-ic-copy-path` | Two overlapping sheets with a path slash on the front sheet. A rare utility, usually in `⋯`. |
| Cabinet data / Info | `rw-ic-cabinet-info` | A two-drawer cabinet with pulls. Inspects `.rosedoc` and cabinet metadata. |
| More (`⋯`) | `rw-ic-more` | Three filled dots. Reserved for rare secondary utilities. |

## Geometry contract

All eight icons share one geometry:

- `viewBox="0 0 24 24"`, live area roughly 3 to 21.
- `fill="none"`, except the three filled dots of **More**.
- `stroke="currentColor"`, `stroke-width="2"`, which lands at 1.5px when drawn at 18px and 1.33px at 16px, the same as the Start Menu footer.
- `stroke-linecap="round"` and `stroke-linejoin="round"`.
- Button: 32×32px, radius 8px. Icon: 18px by default, 16px compact.
- **No hardcoded colors inside any icon.** Color comes from `currentColor`, set by the button.

**How Convert to Rose stands out.** The Start Menu's own special icon stands out by being a small full-color cartridge, not by glow or extra size. Convert to Rose borrows that idea gently: it keeps the exact line discipline of its neighbors and earns its special status only through color, a dusty-rose stroke with a soft tinted button wash and a hairline edge. No glow, no fill clutter, no extra size.

## Using the sprite

```html
<svg class="rw-ic" viewBox="0 0 24 24" aria-hidden="true" focusable="false">
  <use href="assets/rosewood-action-icons-sprite.svg#rw-ic-pop"/>
</svg>
```

Copy the sprite into your ROM. External `<use>` references need the file to be served from the same origin.

## Inline SVG snippets

Each snippet is the same geometry as the matching sprite symbol.

### Convert to Rose · `rw-ic-convert-to-rose`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <path d="M12 12C10.07 10.97 8.96 9.38 8.96 7.84C8.96 6.3 10.32 5.05 12 5.05C13.68 5.05 15.04 6.3 15.04 7.84C15.04 9.38 13.93 10.97 12 12Z"/>
  <path d="M12 12C13.03 10.07 14.62 8.96 16.16 8.96C17.7 8.96 18.95 10.32 18.95 12C18.95 13.68 17.7 15.04 16.16 15.04C14.62 15.04 13.03 13.93 12 12Z"/>
  <path d="M12 12C13.93 13.03 15.04 14.62 15.04 16.16C15.04 17.7 13.68 18.95 12 18.95C10.32 18.95 8.96 17.7 8.96 16.16C8.96 14.62 10.07 13.03 12 12Z"/>
  <path d="M12 12C10.97 13.93 9.38 15.04 7.84 15.04C6.3 15.04 5.05 13.68 5.05 12C5.05 10.32 6.3 8.96 7.84 8.96C9.38 8.96 10.97 10.07 12 12Z"/>
</svg>
```

### Pop · `rw-ic-pop`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <path d="M12.5 4.5H6.5A2 2 0 0 0 4.5 6.5v11A2 2 0 0 0 6.5 19.5h11a2 2 0 0 0 2-2v-6"/>
  <path d="M10.5 13.5 19.5 4.5"/>
  <path d="M14.75 4.5h4.75v4.75"/>
</svg>
```

### Edit · `rw-ic-edit`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <path d="M16.2 4.3a2.05 2.05 0 0 1 2.9 2.9L8.4 17.9l-3.9 1 1-3.9Z"/>
  <path d="m14.3 6.2 3.5 3.5"/>
</svg>
```

### Save / Done · `rw-ic-save`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <path d="m4.75 12.5 4.75 4.75L19.25 7"/>
</svg>
```

### Rename · `rw-ic-rename`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <rect x="2.75" y="6" width="18.5" height="12" rx="2.5"/>
  <path d="M12 8.5v7"/>
  <path d="M10.4 8.5h3.2M10.4 15.5h3.2"/>
  <path d="M5.75 12h3M15.25 12h3"/>
</svg>
```

### Copy path · `rw-ic-copy-path`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <rect x="8.5" y="3.5" width="12" height="12" rx="2"/>
  <path d="M15.5 18.5a2 2 0 0 1-2 2h-8a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2"/>
  <path d="m12.6 11.4 3.8-3.8"/>
</svg>
```

### Cabinet data / Info · `rw-ic-cabinet-info`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <rect x="4.5" y="3.5" width="15" height="17" rx="2"/>
  <path d="M4.5 12h15"/>
  <path d="M10 7.75h4M10 16.25h4"/>
</svg>
```

### More (`⋯`) · `rw-ic-more`

```html
<svg class="rw-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
  <circle cx="5.5" cy="12" r="1.6" fill="currentColor" stroke="none"/>
  <circle cx="12" cy="12" r="1.6" fill="currentColor" stroke="none"/>
  <circle cx="18.5" cy="12" r="1.6" fill="currentColor" stroke="none"/>
</svg>
```

## Button markup

Icon buttons use `data-tip` for the Rosewood tooltip, never `title` ([04](04-interaction-and-components.md), rule 5). An action that cannot be completed right now is left out, not disabled (rule 2).

```html
<!-- signature action: only when the open file is not yet a Rose format -->
<button type="button" class="rw-action-btn rw-action-btn--rose" data-tip="Convert to Rose document" aria-label="Convert to Rose document">
  <svg class="rw-ic" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="assets/rosewood-action-icons-sprite.svg#rw-ic-convert-to-rose"/></svg>
</button>

<span class="rw-act-sep" aria-hidden="true"></span>

<button type="button" class="rw-action-btn" data-tip="Pop onto desk" aria-label="Pop onto desk">
  <svg class="rw-ic" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="assets/rosewood-action-icons-sprite.svg#rw-ic-pop"/></svg>
</button>
<button type="button" class="rw-action-btn" data-tip="Rename" aria-label="Rename">
  <svg class="rw-ic" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="assets/rosewood-action-icons-sprite.svg#rw-ic-rename"/></svg>
</button>

<!-- the single primary action stays a labeled button -->
<button type="button" class="rw-btn-primary">Edit</button>
<!-- while editing, the same action becomes: -->
<button type="button" class="rw-btn-primary">
  <svg class="rw-ic" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="assets/rosewood-action-icons-sprite.svg#rw-ic-save"/></svg>Done
</button>
```

A typical canvas header reads, left to right: **Convert to Rose** (only when it applies), a divider, the everyday icon actions such as **Pop** and **Rename**, then the primary action.

## In menus

Right-click menus and the `⋯` menu place the matching icon beside each label, drawn at about 14px. Menu icons are muted until the row is hovered or focused. See [04](04-interaction-and-components.md), rule 4.

## CSS

Token-driven, so one `.dsc` rules all:

```css
/* Rosewood OS · Shared SVG Action-Icon Kit (v1) */
.rw-action-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  padding: 0;
  border: var(--dex-role-edge-w, 1px) solid transparent;
  border-radius: 8px;
  background: transparent;
  color: var(--dex-role-icon, var(--dex-mute, var(--dex-role-btn-ink)));
  cursor: pointer;
  transition: background 110ms ease, color 110ms ease, border-color 110ms ease;
}
.rw-action-btn .rw-ic,
.rw-action-btn svg { width: 18px; height: 18px; display: block; flex: 0 0 auto; }
.rw-action-btn--compact .rw-ic,
.rw-action-btn--compact svg { width: 16px; height: 16px; }

.rw-action-btn:hover,
.rw-action-btn:focus-visible,
.rw-action-btn[aria-expanded="true"] {
  background: var(--dex-role-hover, var(--dex-hover, var(--dex-role-btn-hover)));
  color: var(--dex-role-ink, var(--dex-ink, var(--dex-role-btn-ink)));
  outline: none;
}
.rw-action-btn:focus-visible {
  border-color: var(--dex-role-field-focus, var(--dex-accent));
}
.rw-action-btn[aria-pressed="true"] {
  background: var(--dex-role-select);
  color: var(--dex-role-select-ink);
}

/* Signature: Convert to Rose */
.rw-action-btn--rose {
  color: var(--dex-role-rose, var(--dex-rose-accent, var(--dex-accent)));
  background: color-mix(in srgb, var(--dex-role-rose, var(--dex-rose-accent, var(--dex-accent))) 12%, transparent);
  border-color: color-mix(in srgb, var(--dex-role-rose, var(--dex-rose-accent, var(--dex-accent))) 34%, transparent);
}
.rw-action-btn--rose:hover,
.rw-action-btn--rose:focus-visible {
  color: var(--dex-role-rose, var(--dex-rose-accent, var(--dex-accent)));
  background: color-mix(in srgb, var(--dex-role-rose, var(--dex-rose-accent, var(--dex-accent))) 20%, transparent);
  border-color: color-mix(in srgb, var(--dex-role-rose, var(--dex-rose-accent, var(--dex-accent))) 50%, transparent);
}

/* Hairline divider between the signature action and the everyday tools */
.rw-act-sep {
  width: 1px;
  height: 18px;
  margin: 0 5px;
  background: var(--dex-role-edge-soft, var(--dex-line));
}

/* Save / Done glyph inside the primary action */
.rw-btn-primary svg { width: 15px; height: 15px; display: block; }
```

The primary action itself is painted with the `--dex-role-cta-*` tokens from [03](03-mira-dsc-and-visual-bar.md).
