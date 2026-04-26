---
id: ghost-core-search-news-article-cards
name: Search — News Article Cards
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35680
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — News Article Cards

A compact card used to represent a news article result within the search results page. Appears within the Results List or a horizontal carousel. Contains a thumbnail, headline, category tag, and publication date in a tight row layout optimised for scanning.

---

## Dimensions

| Breakpoint | Width  | Height | Notes                       |
|------------|--------|--------|-----------------------------|
| `X-Large`  | 400px  | 76px   | Default card size (desktop) |

---

## States

| State   | Description                                      |
|---------|--------------------------------------------------|
| Default | Standard resting state                           |
| Hover   | Card-HoverOverlay applied over card surface      |
| Active  | Pressed / tap state                              |

---

## Anatomy

```
┌──────────────────────────────────────────────────────┐
│  [Thumb 80×60]  Headline title text — up to 2 lines  │  ← 76px
│                 News · 3 hours ago                   │
└──────────────────────────────────────────────────────┘
```

- **Thumbnail** — 80×60px image, left-aligned
- **Headline** — 1–2 lines, truncated with ellipsis on overflow
- **Meta row** — Category label + separator + relative date

---

## Tokens

| Element        | Token                              |
|----------------|------------------------------------|
| Headline text  | `{S.Color.Text.Default.Emphasis}`  |
| Meta text      | `{S.Color.Text.Default.Subtle}`    |
| Card background| `{S.Color.Background.Surface.*}`   |
| Card border    | `{S.Color.Border.Default.*}`       |
| Hover overlay  | `{C.Card.HoverOverlay}`            |

---

## Usage Guidelines

- Highlight matched search terms in the headline where possible
- Category label should link to the filtered category results
- Relative date: "2 hours ago", "Yesterday", "3 Mar 2025"
- Do not truncate the category label — shorten the headline instead

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-news-article-cards.md`
2. **Hover overlay** — update `{C.Card.HoverOverlay}` in Component layer for brand colour
3. **Thumbnail border radius** — inherits from `{C.BorderRadius.Image}`
4. **Typography scale** — headline and meta sizes driven by Semantic typography tokens
