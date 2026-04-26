---
id: ghost-core-footers-brand-element
name: Brand Element
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22170:285878
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Brand Element

The club crest, wordmark, or logo lockup displayed in the footer. Anchors the footer's brand identity and links back to the homepage. Always present — the primary brand identifier in the footer context.

---

## Dimensions

| Property | Value  |
|----------|--------|
| Width    | 1688px (canvas) |
| Content  | 1456 × 324px    |

---

## Structure

Brand Element is an asset container — its visual output depends entirely on the brand's logo/crest assets. The component defines the container size, padding, and link behaviour.

Typical contents:
- Club crest (SVG)
- Wordmark / full logo (SVG)
- Stacked crest + wordmark lockup

---

## Tokens

Brand Element uses container-level Semantic tokens:

| Token                            | Usage                              |
|----------------------------------|------------------------------------|
| `{S.Color.Background.Surface.*}` | Container background (if distinct) |
| `{P.Size.*}`                     | Padding around logo                |

Logo colours are **not tokenised** — they are fixed brand assets defined outside the token system.

---

## Anatomy

```
┌─────────────────────────────────────────────┐
│   [Crest SVG]   [Wordmark / Club Name]      │ ← Links to homepage
└─────────────────────────────────────────────┘
```

---

## Usage Guidelines

- Always links to homepage (`/`)
- Logo clear space must be respected — use `{P.Size.*}` padding tokens
- Do not crop, stretch, or recolour the crest/logo asset
- On dark footer backgrounds, ensure the logo variant with appropriate contrast is used (e.g. white logo on dark background)
- Crest is typically positioned left, wordmark to the right — or stacked if space is constrained

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-brand-element.md`
2. **Logo asset** — replace with the new brand's SVG logo/crest; document file path and variants (light/dark)
3. **Container size** — may differ per brand depending on logo proportions; document preferred display dimensions
4. **Variants** — document whether brand uses crest-only, wordmark-only, or a lockup, and in what contexts
