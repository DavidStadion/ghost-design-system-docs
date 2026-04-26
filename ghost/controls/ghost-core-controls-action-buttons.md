---
id: ghost-core-controls-action-buttons
name: Action Buttons
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22098:198418
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Action Buttons

Stacked icon + label buttons used for content-specific quick actions (like, save, share, comment). Vertically oriented — icon above, label below. Typically displayed as a row of 2–4 actions alongside content.

---

## Sizes

| Size    | Width  | Height | Icon       | Notes                          |
|---------|--------|--------|------------|--------------------------------|
| Small   | 69px   | 32px   | 16 × 16px  | Horizontal layout, side by side|
| Default | 45px   | 56px   | 16 × 16px  | Vertical stacked layout        |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Colour Tokens

Token path: `C.Color.ActionButton.{ColourWay}.{Property}.{State}`

| Property         | Description                                      |
|------------------|--------------------------------------------------|
| `Label`          | Button label text colour                         |
| `Icon`           | Icon fill colour                                 |
| `Icon-Background`| Background behind icon                           |
| `Icon-Border`    | Border around icon area                          |
| `Background`     | Overall button background                        |
| `Border`         | Overall button border                            |

---

## Anatomy

```
     ┌──────────┐
     │   Icon   │   ← Icon (16px) with Icon-Background / Icon-Border
     └──────────┘
       Label       ← Label text below icon (Default size)

[Icon] Label        ← Icon left of label (Small size, horizontal)
```

---

## Usage Guidelines

**Use Action Buttons for:**
- Content engagement actions: Like, Save/Bookmark, Share, Comment
- Player profile actions: Follow, Notify
- Displayed as a horizontal row, typically 2–4 buttons

**Do not use when:**
- The action is the primary page CTA — use Common Button
- Only one action is available — use Icon Button or Text Button

**Behaviour:**
- Toggle state (active/inactive) for Like and Save
- Share opens native share sheet or Share Tray overlay
- Comment navigates to or expands comments section

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-action-buttons.md`
2. **Active state** — toggle colour is brand accent; update via `{S.Color.Interaction.*}`
3. **Layout** — Small (horizontal) vs Default (vertical) selection should be documented in the brand's layout standards
4. **Icon set** — action icons (like, save, share) should be confirmed from the brand's icon library when forking
