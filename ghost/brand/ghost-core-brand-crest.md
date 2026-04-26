---
id: ghost-core-brand-crest
name: Brand — Crest
category: brand
figma_file: 7u3dBqNggFnqj9MS4M1yD9
figma_node: 1:1534
figma_page: "Football"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Brand — Crest

The club crest/badge used as a standalone symbol — favicons, app icons, avatar frames, error pages, and small-context UI. Crests are variants within the same component sets as the club logos in the Asset Library.

Asset library file key: `7u3dBqNggFnqj9MS4M1yD9`

---

## Relationship to Logos

Crests and logos live in the same component sets in the Asset Library. The `ColourWay` variant property controls which version is used:

| ColourWay   | When to use                                           |
|-------------|-------------------------------------------------------|
| `Colour`    | Full-colour crest — light/neutral surfaces            |
| `White`     | White crest — dark surfaces, image overlays, error pages |
| `Black`     | Black crest — print, white backgrounds               |
| `Default`   | Placeholder only — never use in production            |

The SaudiPro component set explicitly exposes ColourWay as a variant property. For other leagues, colour variants may be managed as separate components within the set.

---

## Where Crests Appear in Ghost Components

| Component                      | Crest size | ColourWay typically used |
|-------------------------------|------------|--------------------------|
| Error Page — 404               | 80×80px    | White (dark bg)          |
| Error Page — 500               | 80×80px    | White (dark bg)          |
| Site Header                    | varies     | Colour or White          |
| Player Cards                   | small      | Colour                   |
| Match / Fixture Cards          | varies     | Colour or White          |
| Footer Brand Element           | varies     | White (dark bg)          |
| App icon / Favicon             | 16–512px   | Colour                   |

---

## Usage Guidelines

- Crests are SVG — they scale without quality loss; reference by variant, not by pixel size
- Minimum legible size: 24×24px. Below this, use a simplified favicon-only variant if available
- Do not crop, rotate, recolour, or add effects to the crest
- On image backgrounds always use the `White` ColourWay for maximum legibility
- Maintain clear space equal to 25% of the crest height on all four sides

---

## Theming / Cloning Guide

1. **For a new brand** — locate the club's `Team=` variant in the correct league component set
2. **No existing variant** — add a new `Team=` variant to the correct component set in the Asset Library (not in the brand fork file)
3. **Favicon** — confirm whether a simplified/reduced-detail crest exists for very small sizes; document it here if so
4. **Error pages** — both 404 and 500 reference an 80×80px `White` ColourWay crest; confirm this exists for the new club before launching
