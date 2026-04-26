---
id: ghost-core-elevation
name: Elevation
category: effects
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 1:14
figma_page: "- Elevation"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Elevation

Elevation defines the visual stacking order of UI layers through shadow depth. Ghost uses a minimal 4-level elevation scale — surfaces that don't need to feel raised use no shadow at all.

> The Elevation Figma page is currently a placeholder — elevation values are documented here and applied via Semantic shadow tokens.

---

## Elevation Scale

| Level        | Token                    | Shadow value (approx)                        | Typical usage                    |
|--------------|--------------------------|----------------------------------------------|----------------------------------|
| `0` Flat     | `{S.Shadow.None}`        | None                                         | Page background, static cards    |
| `1` Raised   | `{S.Shadow.Raised}`      | `0 1px 3px rgba(0,0,0,0.12)`                 | Cards, default interactive tiles |
| `2` Floating | `{S.Shadow.Floating}`    | `0 4px 12px rgba(0,0,0,0.16)`                | Dropdowns, tooltips              |
| `3` Overlay  | `{S.Shadow.Overlay}`     | `0 8px 24px rgba(0,0,0,0.20)`                | Modals, drawers                  |

---

## Usage Rules

- **Never apply elevation to full-page backgrounds** — only to floating or layered surfaces
- **Increase elevation on hover** only for interactive tiles (e.g. card hover raises from Level 0 → Level 1)
- **Dropdowns and tooltips always sit at Level 2** — above page content, below modals
- **Modals always at Level 3** — the highest surface in the stack

---

## Z-Index Pairings

Elevation (visual) should correspond to z-index (structural). Recommended pairings:

| Layer        | Elevation | z-index    |
|--------------|-----------|------------|
| Base content | 0 (Flat)  | 0          |
| Sticky header| 1 (Raised)| 100        |
| Dropdowns    | 2 (Float) | 200        |
| Modals/Overlays | 3 (Overlay) | 300   |

---

## Opacity / Scrim

Modal overlays use a scrim layer beneath the modal surface. See `ghost-core-effects.md` for overlay token values.

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-elevation.md`
2. **Shadow colour** — `rgba(0,0,0,*)` is used by default. For brands with coloured shadows, update `{S.Shadow.*}` tokens
3. **Flat brands** — some design languages deliberately avoid all elevation (no shadows). Set all `{S.Shadow.*}` tokens to `none` and confirm with the creative lead
4. **Dark mode note** — on dark surfaces, reduce shadow opacity or switch to `inset` glow effects; document the override here
