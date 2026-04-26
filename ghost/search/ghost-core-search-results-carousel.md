---
id: ghost-core-search-results-carousel
name: Search — Results Carousel
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23065:81746
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Results Carousel

A horizontally scrollable carousel of search results, used to present a category of results (e.g. "Videos matching 'Haaland'") within the broader search results page. Multiple carousels can stack vertically, each representing a different result category.

---

## Dimensions

| Breakpoint | Width   | Height | Notes                         |
|------------|---------|--------|-------------------------------|
| `X-Large`  | 1440px  | 604px  | Full-width desktop carousel   |

---

## Anatomy

```
Videos matching 'Haaland'                        [View all →]

[‹]  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  [›]
     │ Card │  │ Card │  │ Card │  │ Card │
     └──────┘  └──────┘  └──────┘  └──────┘
```

- Section heading identifies result category
- "View all" link navigates to full filtered results for that category
- Carousel paddles for desktop navigation
- Mobile: swipe gesture

---

## Sub-Components

| Component         | File reference                                  |
|-------------------|-------------------------------------------------|
| Carousel Paddles  | `ghost-core-controls-carousel-paddles.md`       |
| List — Carousel   | `ghost-core-grids-list-carousel.md`             |

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-results-carousel.md`
2. Visual tokens and paddle colours are in the referenced component files — update those for brand changes
3. **Category heading style** — update heading typography in Semantic layer
