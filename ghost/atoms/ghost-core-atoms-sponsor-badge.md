---
id: ghost-core-atoms-sponsor-badge
name: Sponsor Badge
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22597:96607
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Sponsor Badge

A branded sponsor attribution component — displays a "Presented by [Sponsor Logo]" or "Powered by [Sponsor Logo]" lockup. Used alongside sponsored content sections, features, or statistics panels. Larger and more prominent than the Badges atom — this is a partnership display, not a status indicator.

---

## Sizes

| Size    | Breakpoint | Width  | Height |
|---------|------------|--------|--------|
| Small   | X-Large    | 156px  | 40px   |
| Small   | Small      | 156px  | 40px   |
| Default | X-Large    | 172px  | 56px   |
| Default | Small      | 190px  | 56px   |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Breakpoints

| Breakpoint | Token key  |
|------------|------------|
| Mobile     | `Small`    |
| Desktop    | `X-Large`  |

---

## Anatomy

```
┌──────────────────────────────┐
│  Presented by  [Sponsor Logo]│
└──────────────────────────────┘
```

- Label text: "Presented by", "Powered by", "In partnership with", or "Official Partner of" — content is CMS-driven
- Sponsor logo: SVG asset, not icon system
- Logo proportions are fixed by the sponsor's brand guidelines

---

## Tokens

Sponsor Badge uses Semantic tokens — no dedicated Component token set:

| Element       | Token                              |
|---------------|------------------------------------|
| Label text    | `{S.Color.Text.Default.Subtle}`    |
| Background    | `{S.Color.Background.Surface.*}`   |

Sponsor logo colours are not tokenised — governed by the sponsor's own brand guidelines.

---

## Usage Guidelines

- Sponsor Badge placement and wording is contractually governed — always confirm with commercial/partnerships team before changing
- Sponsor logo must appear at the minimum size specified in the partnership agreement
- Do not alter logo proportions, colours, or clear space
- Sponsor Badge is always accompanied by sponsor logo — never label-only
- On dark backgrounds, ensure the sponsor has provided a light/white logo variant

**Accessibility:**
- `aria-label="Sponsored by [Sponsor Name]"` on the container

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-sponsor-badge.md`
2. **Label text colour** — update `{S.Color.Text.Default.Subtle}` in Semantic layer
3. **Sponsor assets** — document the current sponsor logo file location and any variant requirements (light/dark)
4. **Wording** — confirm partnership agreement wording for the new brand and document here
