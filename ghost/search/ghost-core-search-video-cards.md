---
id: ghost-core-search-video-cards
name: Search — Video Cards
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35683
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Video Cards

A square-format media card used to present a standalone video within search results. Larger and more visually prominent than the article row cards — used in carousels or a dedicated video results section. Contains a thumbnail with play icon overlay, video title, and duration badge.

---

## Dimensions

| Breakpoint | Width  | Height | Notes                         |
|------------|--------|--------|-------------------------------|
| `X-Large`  | 292px  | 290px  | Square card (desktop)         |

---

## States

| State   | Description                                      |
|---------|--------------------------------------------------|
| Default | Standard resting state                           |
| Hover   | Card-HoverOverlay applied; play icon may animate |
| Active  | Pressed / tap state                              |

---

## Anatomy

```
┌───────────────────────────────┐
│                               │
│       [  ▶  Play  ]           │  ← Thumbnail 292×180px (approx)
│                               │
│  [4:32]                       │  ← Duration badge (bottom-left)
├───────────────────────────────┤
│  Video title up to 2 lines    │  ← Card body
│  Views · Published date       │
└───────────────────────────────┘
```

- **Thumbnail** — fills card width, ~16:9 aspect ratio
- **Play icon** — centred overlay on thumbnail
- **Duration badge** — bottom-left corner of thumbnail (e.g. "4:32")
- **Title** — 1–2 lines below the thumbnail
- **Meta row** — view count and/or relative publication date

---

## Tokens

| Element          | Token                              |
|------------------|------------------------------------|
| Card background  | `{S.Color.Background.Surface.*}`   |
| Card border      | `{S.Color.Border.Default.*}`       |
| Hover overlay    | `{C.Card.HoverOverlay}`            |
| Title text       | `{S.Color.Text.Default.Emphasis}`  |
| Meta text        | `{S.Color.Text.Default.Subtle}`    |
| Play icon fill   | `{S.Color.Fill.Inverse.Main}`      |
| Duration badge bg| `{S.Color.Background.Overlay.*}`   |
| Duration text    | `{S.Color.Text.Inverse.Main}`      |

---

## Usage Guidelines

- Use in a horizontal carousel when multiple video results are shown
- Play icon should be visible at rest, not only on hover — key accessibility signal
- Duration badge is always shown if duration data is available
- Avoid text over the thumbnail; use the card body for all text content

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-video-cards.md`
2. **Hover overlay** — update `{C.Card.HoverOverlay}` in Component layer
3. **Card border radius** — driven by `{C.BorderRadius.Card}`; for rounded brands increase to `{S.BorderRadius.Medium}` or `Large`
4. **Play icon style** — circle background can be tinted to brand primary; update `{C.Card.PlayIcon.*}` if component token exists
