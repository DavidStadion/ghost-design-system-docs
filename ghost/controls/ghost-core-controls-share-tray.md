---
id: ghost-core-controls-share-tray
name: Share Tray
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:755148
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Share Tray

A compact icon button specifically for triggering share actions on content items (articles, videos, gallery). Uses the Share Button master component internally. Distinct from Social Buttons — Share Tray is about sharing *content*, Social Buttons are about following *platforms*.

---

## Sizes

| Size    | Button (outer) | Master     | Icon       |
|---------|----------------|------------|------------|
| Default | 40 × 40px      | 36 × 36px  | 20 × 20px  |

---

## Colour Ways

| ColourWay | Description                                     |
|-----------|-------------------------------------------------|
| `Default` | On light/neutral background                     |
| `Inverse` | On dark/brand-coloured background               |

---

## States

| State    | Description               |
|----------|---------------------------|
| `Enabled`| Default interactive state |
| `Hover`  | Cursor over               |
| `Active` | Being pressed             |

---

## Colour Tokens

Token path: `C.Color.ShareButton.{ColourWay}.{Property}.{State}`

| Property               | Description                                        |
|------------------------|----------------------------------------------------|
| `Icon`                 | Share icon fill colour                             |
| `Icon-Background`      | Background behind icon                             |
| `Icon-Border`          | Border around icon area                            |
| `Container-Background` | Outer button background                            |
| `Container-Border`     | Outer border — transparent by default              |
| `Contents-Background`  | Inner content area — transparent by default        |
| `Contents-Border`      | Inner content area border — transparent by default |

---

## Anatomy

```
┌──────────────────┐  ← Container
│  ┌────────────┐  │  ← Icon-Background / Icon-Border
│  │ Share icon │  │  ← SocialIcons (share variant)
│  └────────────┘  │
└──────────────────┘
```

---

## Usage Guidelines

- Place on article cards, video players, and gallery items
- Typically triggers a native share sheet on mobile or a dropdown of share options on desktop
- One per content item — do not stack multiple Share Tray instances

**Accessibility:**
- `aria-label="Share this article"` (or appropriate content type)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-share-tray.md`
2. Remap `{S.Color.Interaction.*}` tokens in the Semantic layer for new brand colours
3. The Share icon itself is a fixed asset — only container styling changes per brand
