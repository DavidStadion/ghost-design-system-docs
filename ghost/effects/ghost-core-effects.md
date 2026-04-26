---
id: ghost-core-effects
name: Effects
category: effects
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 1:12
figma_page: "- Effects"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Effects

Visual effects applied to components — shadows, blurs, and inner glows. Defined as Figma styles and referenced by name in component files. Ghost effects are intentionally minimal and subtle; the system does not use heavy shadows or decorative blurs.

> The Effects Figma page is currently a placeholder — effects are applied directly via component and semantic tokens in Tokens Studio.

---

## Shadow Tokens

Shadows in the system are referenced via the `S.Shadow.*` semantic token group.

| Token                      | Usage                                      |
|----------------------------|--------------------------------------------|
| `{S.Shadow.Card.Default}`  | Default card rest shadow                   |
| `{S.Shadow.Card.Hover}`    | Elevated card shadow on hover              |
| `{S.Shadow.Modal}`         | Modal/dialog shadow                        |
| `{S.Shadow.Dropdown}`      | Dropdown panel shadow                      |
| `{S.Shadow.None}`          | Explicit no-shadow override                |

---

## Focus Ring

The focus ring is an effect applied to interactive elements (buttons, inputs, links) for keyboard navigation.

| Token                  | Value        | Usage                          |
|------------------------|--------------|--------------------------------|
| `{S.Color.Focus.*}`    | Brand primary | Outline colour                |
| `{S.BorderWidth.Focus}`| 2px          | Ring width                     |
| `{S.Shadow.Focus}`     | —            | Optional glow shadow on focus  |

---

## Opacity / Layer Blending

See also: `ghost-core-opacity.md` for the opacity token scale.

| Token                          | Usage                                       |
|-------------------------------|---------------------------------------------|
| `{S.Color.Overlay.ModalBackground}` | Modal scrim — `rgba(0,0,0,0.5)`     |
| `{S.Color.Overlay.ImageOverlay}`    | Gradient overlay on media images      |
| `{S.Color.Overlay.CardHover}`       | Card hover tint overlay               |

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-effects.md`
2. **Card shadows** — update `{S.Shadow.Card.*}` in Semantic layer for new brand depth language
3. **Focus ring colour** — follows `{S.Color.Focus.*}` which is typically brand primary
4. **Rounded brand note** — very rounded brands (Inter Miami style) may want a soft box-glow instead of a hard focus outline; add as `{S.Shadow.Focus}` override
