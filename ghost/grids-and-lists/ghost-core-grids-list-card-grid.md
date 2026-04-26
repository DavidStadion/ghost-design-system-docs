---
id: ghost-core-grids-list-card-grid
name: List — Card Grid
category: grids-and-lists
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22964:36146
figma_page: " - Grids and Lists"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# List — Card Grid

A responsive grid layout for displaying collections of content cards. The most common content pattern in the system — used for news feeds, match lists, video libraries, and search results. Cards are uniform in size within a grid; layout adapts across breakpoints.

---

## Dimensions

| Property | Value  |
|----------|--------|
| Canvas   | 2508 × 7915px (multiple breakpoint configs) |
| Card (ContentHoldingItem) | 400 × 632px |

---

## Grid Configuration

| Breakpoint | Columns | Card width | Gutter |
|------------|---------|------------|--------|
| `X-Large`  | 3       | ~400px     | `{S.Grid-Gutter.XL}` |
| `Large`    | 3       | ~400px     | `{S.Grid-Gutter.L}`  |
| `Medium`   | 2       | ~400px     | `{S.Grid-Gutter.M}`  |
| `Small`    | 1       | Full width | `{S.Grid-Gutter.S}`  |

---

## Sub-Components

| Component              | Description                                      |
|------------------------|--------------------------------------------------|
| `ContentHoldingItem`   | Individual card (400 × 632px) — content card     |
| `PlaceholderItem`      | Full-width placeholder slot (1232 × 240px) — for ads or promo units |

---

## Colour Tokens

Card Grid is a layout pattern — visual tokens live in the card components it contains. Container tokens:

| Token                              | Usage                                |
|------------------------------------|--------------------------------------|
| `{S.Color.Background.Default.*}`   | Page/section background              |
| `{S.Color.Background.Surface.*}`   | Card surface (if distinct from page) |
| `{C.Card.Enabled/Hover/Active}`    | Card interaction states              |

---

## Anatomy

```
┌──────────┐  ┌──────────┐  ┌──────────┐   ← Row 1 (X-Large: 3 cols)
│  Card    │  │  Card    │  │  Card    │
└──────────┘  └──────────┘  └──────────┘

┌──────────────────────────────────────┐   ← PlaceholderItem (ad/promo slot)
│            [Ad / Promo]              │
└──────────────────────────────────────┘

┌──────────┐  ┌──────────┐  ┌──────────┐   ← Row 2
│  Card    │  │  Card    │  │  Card    │
└──────────┘  └──────────┘  └──────────┘
```

---

## Usage Guidelines

- Card Grids are the primary content discovery pattern — news, videos, fixtures, results
- `PlaceholderItem` slots are positioned at regular intervals for ad insertion (e.g. every 6 cards)
- Card count per page load: typically 9 or 12 (divisible by 3)
- Combine with Pagination or infinite scroll — document approach per brand

**Content rules:**
- All cards in a grid must be the same type (no mixing article cards with video cards in one grid without a filter/tab above)
- Empty grid state → use `List — No Results` component

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-grids-list-card-grid.md`
2. **Gutter and column widths** — governed by `{S.Grid-Gutter.*}` and Layout tokens; update in Semantic layer for new brand grid system
3. **Card style** — card appearance is driven by the card component tokens, not this layout; update card files separately
4. **PlaceholderItem** — confirm ad slot positions for new brand with commercial team
