---
id: ghost-core-search-base-page
name: Search — Base Page
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35678
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Base Page

The full search experience page. Contains the search input field at the top, followed by stacked result sections — each a carousel or list representing a different content category (Videos, News, Players, etc.). Also handles the No Results state when a query returns nothing.

---

## Dimensions

| Breakpoint | Width   | Notes                                           |
|------------|---------|-------------------------------------------------|
| `X-Large`  | 1440px  | Full-width desktop layout                       |
| `Small`    | 360px   | Mobile layout — single column, stacked sections |

### No Results State

| Breakpoint | Width   | Height | Notes                          |
|------------|---------|--------|--------------------------------|
| `X-Large`  | 1440px  | 720px  | Centred no-results message     |

---

## Anatomy

```
┌──────────────────────────────────────────────────────────────┐
│  [Search Input Field]                                        │  ← Input at top
├──────────────────────────────────────────────────────────────┤
│  News matching 'Haaland'                     [View all →]   │
│  [Row] [Row] [Row]                   ← Results List          │
├──────────────────────────────────────────────────────────────┤
│  Videos matching 'Haaland'                   [View all →]   │
│  [Card] [Card] [Card] [Card]         ← Results Carousel      │
├──────────────────────────────────────────────────────────────┤
│  Players matching 'Haaland'                  [View all →]   │
│  [Player Card] [Player Card]         ← Results Carousel      │
└──────────────────────────────────────────────────────────────┘
```

### No Results State

```
┌──────────────────────────────────────────────────────────────┐
│  [Search Input Field]                                        │
│                                                              │
│              [Illustration / Icon]                           │
│          No results for 'xyzabc'                             │
│       Try searching for a player, team or fixture            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Sub-Components

| Component               | File reference                                    |
|-------------------------|---------------------------------------------------|
| Search Input Field      | `ghost-core-search-input-field.md`                |
| Results Carousel        | `ghost-core-search-results-carousel.md`           |
| Results List            | `ghost-core-search-results-lists.md`              |
| News Article Cards      | `ghost-core-search-news-article-cards.md`         |
| Video Article Cards     | `ghost-core-search-video-article-cards.md`        |
| Gallery Article Cards   | `ghost-core-search-gallery-article-cards.md`      |
| Video Cards             | `ghost-core-search-video-cards.md`                |
| Player Cards            | `ghost-core-search-player-cards.md`               |
| List — No Results       | `ghost-core-grids-list-no-results.md`             |

---

## Page States

| State        | Description                                                   |
|--------------|---------------------------------------------------------------|
| `Empty`      | Search input open, no query entered — show recent/trending    |
| `Loading`    | Query submitted, results fetching — show skeleton cards       |
| `Results`    | Results returned — stack category sections vertically         |
| `No Results` | Query returned zero results — show no-results message         |

---

## Tokens

Uses Semantic tokens — no dedicated Component token for the page shell:

| Element          | Token                                 |
|------------------|---------------------------------------|
| Page background  | `{S.Color.Background.Default.*}`      |
| Section heading  | `{S.Color.Text.Default.Emphasis}`     |
| Divider          | `{S.Color.Border.Default.*}`          |
| No results text  | `{S.Color.Text.Default.Subtle}`       |

---

## Behaviour

- Results sections render in priority order: News → Videos → Players → Galleries
- Each section only renders if it has results — no empty sections shown
- "View all →" link navigates to a filtered page for that category
- No Results state shows after query returns with 0 results across all categories
- Skeleton animation shown during loading (see `ghost-core-atoms-skeleton-animation.md`)

---

## Accessibility

- `<main>` landmark wraps search results
- Each results section uses `<section>` with `aria-label` for the category
- Live region (`aria-live="polite"`) announces result count when results load
- No Results message is in the live region to be announced automatically

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-base-page.md`
2. **Section order** — confirm result category priority for the brand (e.g. players-first for a club with a strong squad identity)
3. **No Results illustration** — brand-specific artwork; update the illustration asset reference
4. **Page background** — driven by `{S.Color.Background.Default.*}`; for brands with dark search pages, toggle to the Inverse surface token
