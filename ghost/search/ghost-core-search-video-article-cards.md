---
id: ghost-core-search-video-article-cards
name: Search — Video Article Cards
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35681
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Video Article Cards

A compact card for representing a video article (editorial with embedded video) within search results. Shares the same 400×76px row layout as the News Article Card but adds a video-type indicator (play icon or "Video" label) to distinguish the content type.

---

## Dimensions

| Breakpoint | Width  | Height | Notes                             |
|------------|--------|--------|-----------------------------------|
| `X-Large`  | 400px  | 76px   | Default card size (desktop)       |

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
│       [▶]       Video · 3 hours ago                  │
└──────────────────────────────────────────────────────┘
```

- **Thumbnail** — 80×60px with optional play icon overlay
- **Video indicator** — play icon badge or "Video" category label in meta row
- **Headline** — 1–2 lines, truncated with ellipsis on overflow
- **Meta row** — "Video" type label + separator + relative date

---

## Tokens

| Element        | Token                              |
|----------------|------------------------------------|
| Headline text  | `{S.Color.Text.Default.Emphasis}`  |
| Meta text      | `{S.Color.Text.Default.Subtle}`    |
| Card background| `{S.Color.Background.Surface.*}`   |
| Card border    | `{S.Color.Border.Default.*}`       |
| Hover overlay  | `{C.Card.HoverOverlay}`            |
| Play icon      | `{S.Color.Fill.Default.Emphasis}`  |

---

## Usage Guidelines

- Video indicator must be visually distinct from news — use play icon on thumbnail
- Duration badge (e.g. "4:32") can be overlaid on the thumbnail bottom-right corner
- "Video" label in the meta row doubles as a category filter link

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-video-article-cards.md`
2. **Hover overlay** — update `{C.Card.HoverOverlay}` in Component layer
3. **Play icon colour** — driven by `{S.Color.Fill.Default.Emphasis}`; for inverse surfaces, override to `{S.Color.Fill.Inverse.Main}`
4. **Thumbnail border radius** — inherits from `{C.BorderRadius.Image}`
