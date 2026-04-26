---
id: ghost-core-banners-banner-ticker
name: Banner Ticker
category: banners
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22648:1067361
figma_page: "- Banners"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Banner Ticker

A horizontally scrolling text banner — a continuous marquee strip typically used for live scores, breaking news, transfer updates, or promotional messages. Sits as a full-width strip, often directly below the Site Header or above the footer.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 2938px |
| Height   | 2188px (multiple configurations) |

### Item sizes

| Type        | Width  | Height | Description                          |
|-------------|--------|--------|--------------------------------------|
| `Default`   | 80px   | 24px   | Standard text ticker item            |
| `Numbered`  | 113px  | 24px   | Numbered ticker item (e.g. "1. ...")  |

---

## Types

| Type       | Description                                               |
|------------|-----------------------------------------------------------|
| `Default`  | Plain text items scrolling continuously                   |
| `Numbered` | Numbered items — ordered list (e.g. top stories, results) |

---

## Anatomy

```
┌──────────────────────────────────────────────────────────────┐
│  Man City 2–1 Arsenal  ·  Liverpool 0–0 Chelsea  ·  Tottenh… │ ← Scrolling
└──────────────────────────────────────────────────────────────┘
```

Numbered:
```
┌──────────────────────────────────────────────────────────────┐
│  1. Transfer: Player X joins Club Y  ·  2. Match report…     │
└──────────────────────────────────────────────────────────────┘
```

- Content scrolls continuously left → right (marquee)
- Items separated by `·` or `|` divider
- Speed is configurable in code — document brand preference

---

## Tokens

Banner Ticker uses Semantic tokens directly — no dedicated Component token:

| Element      | Token                              | Usage                    |
|--------------|------------------------------------|--------------------------|
| Text         | `{S.Color.Text.Inverse.Main}`      | Ticker label text        |
| Background   | `{S.Color.Background.Inverse.*}`   | Strip background         |
| Divider      | `{S.Color.Border.Inverse.*}`       | Item separator           |

---

## Usage Guidelines

- Used for high-velocity, time-sensitive content (live scores, breaking news)
- Maximum of one Banner Ticker per page
- Ticker should pause on hover/focus — accessibility requirement
- Do not use for marketing/promotional messages on editorial pages — it diminishes the "live" signal
- Content is CMS-driven and auto-refreshed

**Accessibility:**
- `aria-live="polite"` or `aria-live="off"` — screen readers should not announce every update
- Provide a static alternative view of the ticker content (e.g. a scores widget) for users who need it
- Must be pausable (WCAG 2.2.2 — Pause, Stop, Hide)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-banners-banner-ticker.md`
2. **Background** — typically brand primary or a distinct accent colour; update `{S.Color.Background.Inverse.*}` in Semantic layer
3. **Text** — update `{S.Color.Text.Inverse.Main}` to ensure contrast on the new background
4. **Scroll speed** — document brand preferred speed (px/s) as a code constant here
