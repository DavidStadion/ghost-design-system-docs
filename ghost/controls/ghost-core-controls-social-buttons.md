---
id: ghost-core-controls-social-buttons
name: Social Buttons
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:756016
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Social Buttons

Icon-only buttons carrying platform-specific social media icons (e.g. X/Twitter, Facebook, Instagram, YouTube). Used in footers, share trays, and profile areas. Distinct from Icon Buttons in that the icon is always a social platform glyph, not a UI action icon.

---

## Sizes

| Size    | Button     | Icon       |
|---------|------------|------------|
| Small   | 36 × 36px  | 20 × 20px  |
| Default | 40 × 40px  | 24 × 24px  |

---

## Colour Ways

| ColourWay | Description                                              |
|-----------|----------------------------------------------------------|
| `Default` | On light/neutral background                              |
| `Inverse` | On dark/brand-coloured background                        |

---

## States

| State    | Description                  |
|----------|------------------------------|
| `Enabled`| Default interactive state    |
| `Hover`  | Cursor over button           |

> Social Buttons do not have an `Active` or `Disabled` state in this version.

---

## Colour Tokens

Token path: `C.Color.SocialButton.{ColourWay}.{Property}.{State}`

| Property               | Description                                           |
|------------------------|-------------------------------------------------------|
| `Icon`                 | Social platform icon fill                             |
| `Icon-Background`      | Background behind icon                                |
| `Icon-Border`          | Border around icon area                               |
| `Container-Background` | Outer button background                               |
| `Container-Border`     | Outer button border — transparent by default          |
| `Contents-Background`  | Inner content area — transparent by default           |
| `Contents-Border`      | Inner content area border — transparent by default    |

---

## Anatomy

```
┌──────────────────┐  ← Container (Container-Background, Container-Border)
│  ┌────────────┐  │  ← Icon-Background, Icon-Border
│  │ SocialIcon │  │  ← Social platform icon (SVG)
│  └────────────┘  │
└──────────────────┘
```

---

## Usage Guidelines

**Use Social Buttons for:**
- Platform follow links (Twitter, Facebook, Instagram, YouTube, TikTok, etc.)
- Footer social link rows
- Author/profile social links

**Do not use for:**
- Share actions (use Share Tray / Share Button instead)
- General UI actions (use Icon Buttons instead)

**Accessibility:**
- Always provide `aria-label` with the platform name (e.g. `aria-label="Follow us on Instagram"`)
- Open in a new tab (`target="_blank"`) with `rel="noopener noreferrer"`

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-social-buttons.md`
2. **Colour ways** — remap `{S.Color.Interaction.*}` tokens in the Semantic layer to the new brand palette
3. **Icon style** — platform icons are fixed brand assets; only the container/background colours change per brand
4. **Size** — if the new brand requires a third size, add it at the Primitive level and document here
