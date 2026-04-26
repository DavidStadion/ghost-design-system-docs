---
id: ghost-core-brand-sponsors
name: Brand — Sponsors
category: brand
figma_file: 7u3dBqNggFnqj9MS4M1yD9
figma_node: 1:1535
figma_page: "Sponsors"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Brand — Sponsors

Sponsor logo assets stored in the shared Asset Library (`Asset Library — Crests — Logos`). Used in the site header, footer sponsor strip, kit display, and sponsor badge atom. Each sponsor is a variant within the `SponsorLogo` component set.

Asset library file key: `7u3dBqNggFnqj9MS4M1yD9`

---

## File Structure

```
Sponsors (page 1:1535)
  └── Sponsors (frame 27:189)
        └── Logos (frame 27:192)
              └── SponsorLogo (component set 1:1894)
```

---

## SponsorLogo Component Set

Node ID: `1:1894`

The `SponsorLogo` component set contains all approved sponsor logos as variants. Each variant is a single self-contained logo SVG in the correct reproduction format for digital use.

> Sponsor variants are maintained by the design team as commercial deals are updated. Always use the Asset Library version — do not recreate logos locally.

---

## Sub-Components

| Component     | File reference                            |
|---------------|-------------------------------------------|
| Sponsor Badge | `ghost-core-atoms-sponsor-badge.md`       |
| Footer Sponsors | `ghost-core-footers-sponsors.md`        |

---

## Additional Asset Types in the Library

The Asset Library also contains related brand/partner assets that may be relevant per brand:

| Page                       | Contents                                          |
|----------------------------|---------------------------------------------------|
| `Social` (158:78)          | Social media platform logos                        |
| `Flags` (194:85)           | Country/nationality flags                          |
| `Payment Cards` (170:75)   | Visa, Amex, MasterCard, etc.                       |
| `Apple Pay / Google Pay` (480:78) | Digital wallet logos                     |
| `Apple Store / Play Store` (505:78) | App store badges                        |
| `Broadcasters` (1:2251)    | TV/streaming broadcaster logos                     |
| `Retailers` (712:199)      | Retail partner logos                               |

---

## Usage Guidelines

- Always use the `SponsorLogo` component from the Asset Library — never recreate or rasterise
- Maintain sponsor clear space as specified in the sponsor's own brand guidelines
- Never alter sponsor logo colours, proportions, or add effects
- If a sponsor provides multiple formats, use the format approved for digital reproduction

---

## Governance

- Sponsor logos are updated by the design team when commercial agreements change
- At each season start, audit this component set against the current active sponsorship roster
- Remove expired sponsors from the component set and archive in git/version history
- New sponsors must supply artwork in SVG format before being added

---

## Theming / Cloning Guide

1. **For a new brand** — the `SponsorLogo` component set in the Asset Library is shared; add new sponsor variants directly to it
2. **Brand-specific sponsors** — a club may have sponsors not used by other clients; add those variants and note them here in the brand fork file
3. **Size adjustments** — the component set handles sizing; individual sponsor minimum sizes should be documented per variant if required
4. **Broadcasters** — if the brand's content appears on specific broadcast platforms, reference the `Broadcasters` page assets from the same library
