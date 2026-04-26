---
id: ghost-core-search-gallery-article-cards
name: Search — Gallery Article Cards
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35682
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Gallery Article Cards

A compact card for representing a photo gallery article within search results. Uses the same 400×76px row structure as the News and Video Article Cards but adds a gallery-type indicator (photo icon or image count badge) to signal the content type.

---

## Dimensions

| Breakpoint | Width  | Height | Notes                         |
|------------|--------|--------|-------------------------------|
| `X-Large`  | 400px  | 76px   | Default card size (desktop)   |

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
│       [🖼]      Gallery · 24 photos                  │
└──────────────────────────────────────────────────────┘
```

- **Thumbnail** — 80×60px lead image from the gallery
- **Gallery indicator** — photo/grid icon, or image count badge on thumbnail
- **Headline** — 1–2 lines, truncated with ellipsis on overflow
- **Meta row** — "Gallery" type label + separator + photo count or date

---

## Tokens

| Element        | Token                              |
|----------------|------------------------------------|
| Headline text  | `{S.Color.Text.Default.Emphasis}`  |
| Meta text      | `{S.Color.Text.Default.Subtle}`    |
| Card background| `{S.Color.Background.Surface.*}`   |
| Card border    | `{S.Color.Border.Default.*}`       |
| Hover overlay  | `{C.Card.HoverOverlay}`            |
| Gallery icon   | `{S.Color.Fill.Default.Emphasis}`  |

---

## Usage Guidelines

- Show image count ("48 photos") in the meta row where available
- Gallery icon or count badge on thumbnail helps users identify content type at a glance
- "Gallery" label in the meta row can link to gallery-filtered search results

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-gallery-article-cards.md`
2. **Hover overlay** — update `{C.Card.HoverOverlay}` in Component layer
3. **Gallery icon colour** — driven by `{S.Color.Fill.Default.Emphasis}`
4. **Thumbnail border radius** — inherits from `{C.BorderRadius.Image}`
