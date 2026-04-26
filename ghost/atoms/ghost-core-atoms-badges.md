---
id: ghost-core-atoms-badges
name: Badges
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22015:633927
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Badges

Small visual indicators overlaid on content to communicate status, access level, or content type. Always 16 × 16px — compact enough to sit on thumbnails, avatars, and card corners without obscuring content.

---

## Sizes

| Size   | Dimensions | Notes                         |
|--------|------------|-------------------------------|
| Default| 16 × 16px  | Single fixed size             |

---

## Types

| Type   | Content              | Use case                                      |
|--------|----------------------|-----------------------------------------------|
| `Logo` | Brand/partner logo   | Sponsor or partner content indicator          |
| `Icon` | UI icon (e.g. 🔒)   | Status indicator — premium, locked, live, new |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Anatomy

```
┌──────────────────────┐
│  [Image or article]  │
│                   ┌──┤
│                   │🔒│ ← Badge (16×16px, corner position)
└───────────────────┴──┘
```

- Positioned at a corner of the parent container (typically top-right or bottom-left)
- Never inside the content flow — always overlaid
- Border radius matches `{C.BorderRadius.Icon}` → `{S.BorderRadius.Small}` (2px)

---

## Common Icon Badges

| Icon              | Meaning                  |
|-------------------|--------------------------|
| `Icon-Core/Lock`  | Premium / subscriber-only content |
| Live indicator    | Live content / broadcast  |
| New               | Recently published        |

---

## Usage Guidelines

- Badges are decorative status indicators — always pair with accessible text (e.g. `aria-label="Premium content"` on the parent)
- Use sparingly — badge overuse reduces their signalling value
- Logo badges are for editorially-tagged partner content only — not decoration
- Do not use more than one badge per content item

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-badges.md`
2. **Icon badge colour** — update via Semantic colour tokens; typically brand accent for premium indicator
3. **Logo badge** — replace with new brand's partner logo assets
4. **Border radius** — inherits from `{C.BorderRadius.Icon}` → `{S.BorderRadius.Small}`; update for rounded brands
