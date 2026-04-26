---
id: ghost-core-dropdowns-dropdown
name: Dropdown
category: dropdowns
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22289:443574
figma_page: "- Dropdowns"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Dropdown

A select/trigger control that reveals a list of options when activated. Used for navigation overflow menus, sort controls, form selects, and any context where multiple options need to be contained in a compact trigger. Has two display states: Closed (trigger only) and Open (trigger + panel).

---

## Sizes

| Size    | Width  | Height | Notes                    |
|---------|--------|--------|--------------------------|
| Small   | 89px   | 24px   | Compact — inline use     |
| Default | 119px  | 32px   | Standard form/nav use    |

> Width is content-driven — values above are representative. Trigger expands to label length.

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## States / Variants

| State    | Description                                    |
|----------|------------------------------------------------|
| `Closed` | Trigger visible, panel hidden                  |
| `Open`   | Trigger active, panel revealed below           |

---

## Colour Tokens

Token path: `C.Color.Dropdown.{ColourWay}.{State}.{Property}`

| Property         | Description                                    |
|------------------|------------------------------------------------|
| `Label`          | Trigger label text colour                      |
| `Icon`           | Chevron icon (rotates on open)                 |
| `Background`     | Trigger background                             |
| `Border`         | Trigger border                                 |
| Panel properties | Panel inherits from `{S.Color.Background.Surface.*}` |

---

## Anatomy

### Closed
```
[ Filter label  ▾ ]   ← Trigger (Icon-Core/Chevron down)
```

### Open
```
[ Filter label  ▲ ]   ← Trigger (chevron rotated)
┌───────────────────┐
│  Option 1         │
│  Option 2  ✓      │  ← Selected option
│  Option 3         │
└───────────────────┘
```

- Chevron rotates 180° on open
- Selected option marked with checkmark or highlight
- Panel appears below trigger by default; flips above if viewport space is constrained

---

## Usage Guidelines

- Use Dropdowns for: sort/filter controls, form selects with 5+ options, navigation overflow
- Use Segmented Controller instead for: 2–4 mutually exclusive options (more visually prominent)
- Use Radio buttons instead for: form contexts where all options should be visible at once
- Panel max-height: 300px with internal scroll for long option lists

**Accessibility:**
- `role="combobox"` or `role="button"` with `aria-haspopup="listbox"`
- `aria-expanded="true/false"` on trigger
- `role="option"` on each item
- Keyboard: Enter/Space opens, Arrow keys navigate, Escape closes

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-dropdowns-dropdown.md`
2. **Trigger style** — update `{S.Color.Interaction.*}` tokens for new brand
3. **Panel background** — update `{S.Color.Background.Surface.*}` in Semantic layer
4. **Border radius** — trigger and panel inherit from `{C.BorderRadius.DropDownPanel}` → `{S.BorderRadius.Small}` (2px); override for rounded brands
