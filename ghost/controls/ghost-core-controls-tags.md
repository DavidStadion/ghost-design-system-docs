---
id: ghost-core-controls-tags
name: Tags
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:756373
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Tags

Compact label elements used to categorise, classify or annotate content. Tags can contain a text count, a flag, or a small icon. Non-interactive in their base form — decorative classifiers, not clickable controls. When interactive, they behave as filter triggers.

---

## Sizes

| Size   | Height | Icon/Flag  | Notes                        |
|--------|--------|------------|------------------------------|
| Small  | 16px   | 16 × 16px  | Inline with dense content    |
| Medium | 20px   | 16 × 20px  | Standard card and list use   |

---

## Item Types

| Type    | Content                                      |
|---------|----------------------------------------------|
| `Count` | Numeric label (e.g. article count, score)    |
| `Flag`  | Country/region flag image                    |
| `Icon`  | UI icon (e.g. `Icon-Core/Plus`)              |

---

## Colour Ways

| ColourWay | Description                           |
|-----------|---------------------------------------|
| `Default` | On light/neutral background           |
| `Inverse` | On dark/brand-coloured background     |

---

## Colour Tokens

Token path: `C.Color.Tag.{ColourWay}.{Property}.{State}`

| Property         | Description                                    |
|------------------|------------------------------------------------|
| `Label`          | Tag text colour                                |
| `Icon`           | Icon fill colour                               |
| `Icon-Background`| Background behind icon                         |
| `Icon-Border`    | Border around icon area                        |
| `Background`     | Tag pill/container background                  |
| `Border`         | Tag pill/container border                      |

---

## Anatomy

```
┌──────────────────────────────┐  ← Background / Border
│  [Icon/Flag/Count]  Label   │
└──────────────────────────────┘
```

- Item (icon, flag, or count) is always left-aligned within the tag
- Label follows the item
- Tags do not wrap — single line always

---

## Usage Guidelines

**Use Tags for:**
- Content category labels (e.g. "Match Report", "Transfer News")
- Nationality flags on player profiles
- Count indicators on stats (e.g. "12 goals")

**Do not use Tags when:**
- The user needs to select/deselect them as filters — use Chip instead
- The label needs to be clickable to navigate — use Text Link instead

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-tags.md`
2. **Background and border** — update `{S.Color.Background.*}` and `{S.Color.Border.*}` in the Semantic layer
3. **Pill vs square** — Tags inherit `{C.BorderRadius.Tag}` if defined; otherwise falls back to Semantic. For fully rounded tags, map to `{S.BorderRadius.Full}`
