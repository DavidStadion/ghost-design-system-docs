---
id: ghost-core-search-results-lists
name: Search — Results Lists
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35679
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Results Lists

A vertical list layout for displaying search results as compact rows. Used for article, news, and general content results where the list format is more scannable than a card grid. Each list item is a condensed representation of a result.

---

## Dimensions

| Breakpoint | Width  | Height | Notes                             |
|------------|--------|--------|-----------------------------------|
| `Small`    | 296px  | 608px  | Mobile list — multiple items      |
| `X-Large`  | —      | —      | Desktop — wider with more columns |

### Item size

| Component           | Width  | Height | Description               |
|---------------------|--------|--------|---------------------------|
| `Search-NewsArticle`| 296px  | 88px   | Individual list result row |

---

## Anatomy

```
┌──────────────────────────────────────────┐
│  [Thumbnail 80×60]  Headline text        │  ← Result row (88px)
│                     Category · Date      │
├──────────────────────────────────────────┤
│  [Thumbnail 80×60]  Headline text        │
│                     Category · Date      │
├──────────────────────────────────────────┤
│  [Thumbnail 80×60]  Headline text        │
│                     Category · Date      │
└──────────────────────────────────────────┘
```

---

## Tokens

Uses Semantic tokens — no dedicated Component token:

| Element        | Token                              |
|----------------|------------------------------------|
| Title text     | `{S.Color.Text.Default.Emphasis}`  |
| Meta text      | `{S.Color.Text.Default.Subtle}`    |
| Row background | `{S.Color.Background.Surface.*}`   |
| Row border     | `{S.Color.Border.Default.*}`       |
| Hover          | `{C.Card.Hover}`                   |

---

## Usage Guidelines

- Use Results List for text-heavy result types (news, articles, FAQs)
- Use card grids for media-rich results (videos, galleries)
- Show result count above the list: "Showing 1–20 of 156 results for 'Haaland'"
- Highlight matched search terms in result titles where possible

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-results-lists.md`
2. **Row hover** — driven by `{C.Card.Hover}` token; update in Component layer
3. **Thumbnail border radius** — inherits from Image atom; update `{C.BorderRadius.Image}` for new brand
