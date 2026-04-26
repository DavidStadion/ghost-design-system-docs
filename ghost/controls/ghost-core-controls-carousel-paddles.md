---
id: ghost-core-controls-carousel-paddles
name: Carousel Paddles
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:755785
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Carousel Paddles

Directional navigation controls (previous/next) for carousels and scrollable content rows. Always appear in pairs — left chevron and right chevron. Unlike other controls, Carousel Paddles are exclusively ColourSet-driven, giving each carousel section its own themed paddle colour.

---

## Sizes

| Size    | Outer      | Master     | Icon       |
|---------|------------|------------|------------|
| Default | 44 × 44px  | 40 × 40px  | 24 × 24px  |

---

## Colour Ways

Carousel Paddles use **ColourSets only** — no Default or Inverse.

| ColourWay    | Usage                                |
|--------------|--------------------------------------|
| `ColorSet-1` | Accent palette 1                     |
| `ColorSet-2` | Accent palette 2                     |
| `ColorSet-3` | Accent palette 3                     |
| `ColorSet-4` | Accent palette 4                     |
| `ColorSet-5` | Accent palette 5                     |
| `ColorSet-6` | Accent palette 6                     |

> The active ColourSet is determined by the section/module the carousel sits within. Defined at the section level, not the component level.

---

## States

| State      | Description                                      |
|------------|--------------------------------------------------|
| `Enabled`  | Default — carousel has items to navigate to      |
| `Hover`    | Cursor over paddle                               |
| `Disabled` | No more items in that direction — end of list    |

---

## Border Radius

| Token                              | Resolves to              | Value |
|------------------------------------|--------------------------|-------|
| `{C.BorderRadius.CarouselPaddle}`  | `{S.BorderRadius.Small}` → `{P.BorderRadius.200}` | `2px` |

> For a circular paddle (common in rounded-corner brand systems), override to `{S.BorderRadius.Full}`.

---

## Anatomy

```
┌──────────────────┐       ┌──────────────────┐
│  ‹  Chevron Left │       │  Chevron Right  › │
└──────────────────┘       └──────────────────┘
   Previous paddle              Next paddle
```

- Always deployed as a pair
- Left paddle: `Icon-Core/Chevron left`
- Right paddle: `Icon-Core/Chevron right`
- Positioned overlaying the carousel edge or flanking the content row

---

## Usage Guidelines

- Use on any horizontally scrolling content row (cards, images, media)
- Disable (don't hide) the paddle when at the start or end of the list — provides orientation cue
- On mobile, paddles are typically hidden; swipe gesture handles navigation

**Accessibility:**
- `aria-label="Previous"` / `aria-label="Next"`
- `aria-disabled="true"` on disabled state — do not use `disabled` attribute on carousel paddles (removes from tab order)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-carousel-paddles.md`
2. **ColourSets** — remap `ColorSet-1..6` in the Colour-Sets token layer to the new brand's accent palette
3. **Shape** — for rounded brands (e.g. Inter Miami), change `{C.BorderRadius.CarouselPaddle}` → `{S.BorderRadius.Full}` for circular paddles
4. **Sizing** — if the new brand uses a larger paddle (common in TV/connected device contexts), update at Primitive level
