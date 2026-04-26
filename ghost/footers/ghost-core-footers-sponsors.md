---
id: ghost-core-footers-sponsors
name: Sponsors
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22190:316609
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Sponsors

A component for displaying partner and sponsor logos within the footer. Sponsors are presented as logo tiles — each logo links to the sponsor's website. Multiple layout configurations exist for different sponsor tier groupings.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 1692px |
| Height   | 5342px (multiple tier configurations) |

### Component sizes

| Variant              | Width  | Height | Description                        |
|----------------------|--------|--------|------------------------------------|
| Logo tile (small)    | 196px  | 176px  | Individual sponsor logo container  |
| Logo tile (medium)   | 340px  | 128px  | Wider logo container               |
| Single row assembly  | 1459px | 520px  | One tier of sponsors               |
| Multi-tier assembly  | 1460px | 568px  | Multiple sponsor tiers             |
| Full sponsor block   | 1456px | 1643px | Complete sponsor section           |

---

## Colour Tokens

Token path: `C.Color.Footer-Sponsor.{Property}.{State}`

| Property     | Description                                 |
|--------------|---------------------------------------------|
| `Background` | Logo tile background                        |
| `Border`     | Logo tile border                            |

### States

| State    | Description                                |
|----------|--------------------------------------------|
| `Enabled`| Default — logo displayed                   |
| `Hover`  | Cursor over tile — subtle highlight        |
| `Active` | Being clicked                              |

---

## Anatomy

```
Tier label (optional)
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ [Logo]   │  │ [Logo]   │  │ [Logo]   │  │ [Logo]   │
└──────────┘  └──────────┘  └──────────┘  └──────────┘

Tier label (optional)
┌──────────┐  ┌──────────┐
│ [Logo]   │  │ [Logo]   │
└──────────┘  └──────────┘
```

- Logos are SVG or PNG assets — not icon system
- Tile background is typically white/neutral to ensure logo visibility regardless of footer background
- Tier labels (e.g. "Official Partner", "Kit Supplier") are optional and text-only

---

## Usage Guidelines

- Logo assets are contractually governed — do not alter proportions, colours, or clear space
- Always link to sponsor's homepage with `target="_blank"` and `rel="noopener noreferrer"`
- Tile backgrounds should provide sufficient contrast for the logo (often white even on dark footer)
- Sponsor order within a tier is contractually determined — do not reorder arbitrarily
- Logos should be provided in SVG format where possible for crispness at all sizes

**Accessibility:**
- Each tile needs `aria-label="{Sponsor name} - Official Partner"` or equivalent
- Decorative logos (no link) should use `role="img"` with `alt` text

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-sponsors.md`
2. **Tile background** — often stays white regardless of brand; confirm with brand guidelines
3. **Sponsor assets** — update with new brand's actual sponsor logos; document logo file locations
4. **Tiers** — document tier structure (number of tiers, names, number of logos per tier) for the new brand
5. **Conditional** — some brands may not have commercial sponsors; note if removing entirely
