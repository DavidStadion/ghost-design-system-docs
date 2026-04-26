---
id: ghost-core-grids-list-carousel
name: List — Carousel
category: grids-and-lists
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22984:596964
figma_page: " - Grids and Lists"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# List — Carousel

A horizontally scrollable content list with carousel paddle navigation. Used for featured content rows, related articles, video libraries, and search result previews. Shows multiple cards in a row with overflow indicated by partially-visible cards at the edge.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 2504px |
| Height   | 3671px (multiple type configurations) |

---

## Types

| Type             | Card size    | Description                               |
|------------------|--------------|-------------------------------------------|
| `Search Results` | 296 × 360px  | Compact cards for search result carousel  |
| Standard         | Varies       | Full editorial cards                      |

---

## Sub-Components

| Component         | File reference                                   |
|-------------------|--------------------------------------------------|
| Carousel Paddles  | `ghost-core-controls-carousel-paddles.md`        |
| Individual cards  | Varies by content type                           |

---

## Anatomy

```
Section heading                           [View all →]

[‹]  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──  [›]
     │ Card │  │ Card │  │ Card │  │ Card │  │ Ca...
     └──────┘  └──────┘  └──────┘  └──────┘  └──
```

- Cards peek at the right edge to signal more content (typically 24–40px visible)
- Carousel paddles (`[‹]` `[›]`) overlay the left/right edges on desktop
- On mobile: paddles hidden, swipe gesture used instead
- Section heading row typically includes a "View all" link (Text Button or Text Link)

---

## Scroll Behaviour

| Breakpoint | Navigation        | Scroll amount     |
|------------|-------------------|-------------------|
| Desktop    | Paddle buttons    | One card width    |
| Mobile     | Swipe gesture     | Free scroll / snap|

Scroll snapping: cards snap to grid on release — prevents cards from stopping mid-reveal.

---

## Usage Guidelines

- Maximum visible cards on desktop: 4 (XL), 3 (L), 2 (M)
- Minimum cards for carousel to be worthwhile: 5+ (fewer = use a grid)
- Always include a "View all" link if the full collection is accessible
- Carousel ColourWay is set at the section level — drives paddle colour

**Accessibility:**
- `role="region"` with `aria-label="[Section name] carousel"`
- Keyboard: Tab to paddle buttons, arrow keys can navigate if cards are focusable
- Do not auto-play/auto-advance — causes disorientation

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-grids-list-carousel.md`
2. **Paddle colour** — driven by `ghost-core-controls-carousel-paddles.md` via ColourSet; update ColourSets in token layer
3. **Card peek** — the partially-visible edge card width is a layout constant; document brand preference (typically 24–40px)
4. **Scroll snap** — confirm whether brand uses snap scrolling or free scroll; document here
