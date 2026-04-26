---
id: ghost-core-grids-link-list
name: Link List
category: grids-and-lists
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23063:35829
figma_page: " - Grids and Lists"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Link List

A vertical list of navigational links, each optionally prefixed with an icon or flag. Used for squad lists, competition listings, partner links, and supplementary navigation within page content. Simpler than the Card Grid — text-led with small supporting visuals.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 2030px |
| Height   | 3223px (multiple configurations) |

### Component sizes

| Variant              | Width  | Height | Description                    |
|----------------------|--------|--------|--------------------------------|
| Item (single col)    | 424px  | 180px  | Narrow column link list        |
| Item (double col)    | 860px  | 180px  | Two-column link row            |
| Full assembly (wide) | 1536px | 348px  | Multi-column with sections     |
| Full assembly        | 1798px | 516px  | Maximum-width link list layout |

---

## Item Types

| Type      | Size (icon/flag) | Description                            |
|-----------|------------------|----------------------------------------|
| `Icon`    | 20 × 24px        | UI icon prefix (e.g. `Icon-Core/Info`) |
| `Flag`    | 24 × 16px        | Country flag image                     |
| Text only | —                | No prefix — label only                 |

---

## Colour Tokens

Link List uses `CategoryLink` tokens — the same as Useful Links in the footer.

Token path: `C.Color.CategoryLink.{ColourWay}.{Property}.{State}`

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

| Property     | Description                 |
|--------------|-----------------------------|
| `Label`      | Link text colour            |
| `Background` | Item background             |
| `Border`     | Item border / separator     |

### States

| State    | Description              |
|----------|--------------------------|
| `Enabled`| Default link state       |
| `Hover`  | Cursor over              |
| `Active` | Being clicked            |

---

## Anatomy

```
[🏴󠁧󠁢󠁥󠁮󠁧󠁿]  England Premier League     →
[🏴󠁧󠁢󠁳󠁣󠁴󠁿]  Scotland Premiership       →
[🇩🇪]  Bundesliga                 →
[ℹ]  Competition Rules           →
      About the Tournament        →
```

---

## Usage Guidelines

**Use Link Lists for:**
- Squad rosters (player name + position icon)
- Competition/league listings with flag identifiers
- Partner or affiliate link collections
- Secondary navigation within a content section

**Rules:**
- Icon/flag is always left-aligned
- Arrow indicator (`→`) optional — use when navigating away or to a detail page
- Keep labels concise — one line only, no truncation
- Separators between items are optional — use when visual separation aids scannability

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-grids-link-list.md`
2. **Link colour** — same token as footer Useful Links (`CategoryLink`); updating that token updates both
3. **Icon set** — confirm which icons are used in link lists for the new brand
4. **Flag display** — flags are fixed assets; no token changes needed
