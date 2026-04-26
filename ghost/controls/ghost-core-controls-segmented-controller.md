---
id: ghost-core-controls-segmented-controller
name: Segmented Controller
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22018:1214992
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Segmented Controller

A connected group of mutually exclusive toggle buttons used to switch between views or filter options. All segments are joined into a single visual unit. One segment is always selected. Commonly used for view toggles (Grid / List), time period filters (Week / Month / Season), or content type switches.

---

## Sizes

| Size    | Segment Height | Segment Width | Notes                      |
|---------|---------------|---------------|----------------------------|
| Small   | 32px          | 57px          | Compact toolbars, overlays |
| Default | 36px          | 71px          | Standard use               |

> Width is per-segment and content-driven. 57px / 71px reflects typical 2–3 word labels.

---

## Positions

Each segment has a positional variant affecting border radius and border joining:

| Position | Description                                  |
|----------|----------------------------------------------|
| `Left`   | First segment — left corners rounded         |
| `Middle` | Interior segment — no rounded corners        |
| `Right`  | Last segment — right corners rounded         |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Colour Tokens

Token path: `C.Color.SegmentedControl.{ColourWay}.{SelectionState}.{Property}.{State}`

| Selection State | Description                                  |
|-----------------|----------------------------------------------|
| `Unselected`    | Inactive segment                             |
| `Selected`      | Active/chosen segment                        |

---

## States

| State    | Description                                           |
|----------|-------------------------------------------------------|
| `Enabled`| Default interactive state (applies to Unselected)     |
| `Hover`  | Cursor over an unselected segment                     |
| `Active` | Selection confirmed (applies to Selected)             |

---

## Anatomy

```
┌──────────┬──────────┬──────────┐  ← Joined container
│  Option  │  Option  │  Option  │
│ ████████ │          │          │  ← Selected / Unselected fill
└──────────┴──────────┴──────────┘
   Left      Middle      Right
  (selected)
```

- No gaps between segments — visually contiguous
- Border radius applied only to outer corners (Left: top-left/bottom-left, Right: top-right/bottom-right)
- Middle segments have no border radius

---

## Usage Guidelines

**Use Segmented Controller for:**
- View toggles: Grid / List / Map
- Time filters: Today / Week / Month / Season
- Content type switches: Video / Photos / Text
- Maximum 4 segments — more options should use a Dropdown

**Rules:**
- Always exactly one segment is selected
- Labels should be concise (1–2 words max per segment)
- All segments should be the same width where possible

**Do not use for:**
- Multi-select filtering — use Chip instead
- Navigation between pages — use Tabs or Page Navigation

**Accessibility:**
- `role="group"` with `aria-label` on the container
- `role="radio"` on each segment, `aria-checked="true"` on selected
- Keyboard: Arrow keys navigate, Space/Enter selects

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-segmented-controller.md`
2. **Selected state** — update `Selected` colour tokens in Semantic layer to brand primary
3. **Border radius** — position tokens (Left/Right) control which corners are rounded. For fully rounded brands, update the corner radius in the Semantic or Primitive layer
4. **Width** — if brand uses equal-width segments by default, document the standard width per segment count here
