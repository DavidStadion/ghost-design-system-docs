---
id: ghost-core-atoms-images
name: Images
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22015:633751
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Images

The base image component — defines aspect ratios, border radius, and attribution treatment for all media images across the design system. Used as a building block inside cards, heroes, galleries, and article content.

---

## Aspect Ratios

| Ratio  | Width  | Height | Use case                                      |
|--------|--------|--------|-----------------------------------------------|
| `1×1`  | 296px  | 296px  | Square — player avatars, thumbnails           |
| `4×3`  | 296px  | 220px  | Standard editorial, match photography         |
| `16×9` | —      | —      | Widescreen video thumbnails, heroes           |
| `3×2`  | —      | —      | Standard landscape editorial                  |

> Additional ratios may exist in the full artboard — confirm in Figma. The token system governs border radius and attribution, not the ratio itself.

---

## Border Radius

| Token                   | Resolves to              | Value |
|-------------------------|--------------------------|-------|
| `{C.BorderRadius.Image}`| `{S.BorderRadius.Small}` → `{P.BorderRadius.200}` | `2px` |

> For brands with fully rounded media (e.g. rounded card images), override to `{S.BorderRadius.Medium}` or `{S.BorderRadius.Large}`.

---

## Attribution

Each image variant includes an `Attribution` sub-component (296 × 48px) — a credit line displayed below or overlaid on the image.

| Token                           | Usage                         |
|---------------------------------|-------------------------------|
| `{S.Color.Text.Default.Subtle}` | Attribution text colour       |
| `{S.Color.Background.Surface.*}`| Attribution background (if opaque) |

---

## Anatomy

```
┌──────────────────────────────┐  ← Image container
│                              │    Border radius: {C.BorderRadius.Image}
│         [Image media]        │
│                              │
└──────────────────────────────┘
  Photo: Photographer Name / Agency   ← Attribution (optional)
```

---

## Usage Guidelines

- Always define the aspect ratio in the image container — never allow freeform image scaling
- Use `object-fit: cover` to fill containers without distortion
- Attribution is required for licensed photography — check content contracts
- Do not apply border radius to full-bleed hero images (edge-to-edge)
- Lazy load images below the fold

**Accessibility:**
- Meaningful images must have descriptive `alt` text
- Decorative images use `alt=""`
- Attribution text does not require alt text (it is visible text)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-images.md`
2. **Border radius** — primary brand differentiator for images; update `{C.BorderRadius.Image}` → `{S.BorderRadius.*}` to match new brand style
3. **Attribution style** — update text and background tokens in Semantic layer if new brand uses a different attribution treatment
4. **Aspect ratios** — document any brand-specific preferred ratios here (e.g. some brands enforce 16×9 everywhere)
