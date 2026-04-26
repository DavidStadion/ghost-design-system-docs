---
id: ghost-core-footers-social-button
name: Social Button (Footer)
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22186:1374187
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Social Button — Footer

The footer-specific instance of the Social Button component. Functionally identical to the core Social Button but documented here as a footer sub-component to capture layout context and footer-specific ColourWay usage.

**Core component reference:** `ghost-core-controls-social-buttons.md`

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 1688px |
| Height   | 1364px |

---

## Colour Ways used in Footer context

| ColourWay | When used                                         |
|-----------|---------------------------------------------------|
| `Default` | Light footer background                           |
| `Inverse` | Dark footer background — most common in footer    |

> Most Ghost-based sites use a dark footer, making `Inverse` the default ColourWay in this context. Confirm per brand.

---

## Layout in Footer

```
[ X ]  [ Facebook ]  [ Instagram ]  [ YouTube ]  [ TikTok ]
```

- Displayed as a horizontal row
- Typically 4–6 platform buttons
- Positioned above Legal Links, often alongside Language Picker

---

## Platform Order (recommended)

1. X (Twitter)
2. Facebook
3. Instagram
4. YouTube
5. TikTok
6. LinkedIn (B2B/corporate brands)

> Confirm active platforms per brand — not all clubs use all platforms.

---

## Sizing

Follows the core Social Button sizes:

| Size    | Button     | Icon       |
|---------|------------|------------|
| Small   | 36 × 36px  | 20 × 20px  |
| Default | 40 × 40px  | 24 × 24px  |

Footer typically uses `Default` size.

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-social-button.md`
2. Token updates are in the core Social Button file — reference that file for token paths
3. **Platforms** — document which platforms are active for this brand here
4. **ColourWay** — note whether this brand uses light or dark footer (determines Default vs Inverse)
