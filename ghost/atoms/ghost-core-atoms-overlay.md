---
id: ghost-core-atoms-overlay
name: Overlay
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22015:633669
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Overlay

Gradient or solid colour layers applied over images and media to improve text legibility, create depth, or indicate interactive states. Applied as a pseudo-element or absolutely-positioned layer — not a standalone component but a core visual primitive used across cards, heroes, and media components.

---

## Variants

| Variant    | Direction                  | Use case                                      |
|------------|----------------------------|-----------------------------------------------|
| `Primary`  | Bottom → Top (180°)        | Text sits at bottom of image (most common)    |
| `Secondary`| Right → Left (270°)        | Text sits on right side of image              |
| `Tertiary` | Top → Bottom (0°)          | Text sits at top of image                     |
| `Radial`   | Centre radial              | Vignette effect, circular focus               |
| `ModalBackground` | Flat opacity          | Scrim behind modals and drawers               |

---

## Colour Tokens

All overlays resolve from `{S.Color.Overlay.*}`:

| Token                           | Value                                                                                          |
|---------------------------------|-----------------------------------------------------------------------------------------------|
| `{S.Color.Overlay.Primary}`     | `linear-gradient(180deg, rgba(Black, 0) 0%, rgba(Black, 1) 100%)`                            |
| `{S.Color.Overlay.Secondary}`   | `linear-gradient(270deg, rgba(Black, 0) 0%, rgba(Black, 1) 100%)`                            |
| `{S.Color.Overlay.Tertiary}`    | `linear-gradient(0deg, rgba(Black, 0) 0%, rgba(Black, 1) 100%)`                              |
| `{S.Color.Overlay.Radial}`      | `radial-gradient(100% 100% at 50% 20%, rgba(Black, 0) 0%, rgba(Black, 0.9) 100%)`           |
| `{S.Color.Overlay.ModalBackground}` | `{P.Color.Opacity.Default.50}` — 50% black flat scrim                                   |

All gradient overlays use `{P.Color.Neutral.Black}` as the base colour.

---

## Anatomy

```
┌──────────────────────────────┐
│         [Image]              │
│                              │
│  ░░░░░░░░░░░░░░░░░░░░░░░░░  │ ← Overlay layer (Primary)
│  ████████████████████████   │    Transparent → Opaque (bottom)
│  [Text content]             │
└──────────────────────────────┘
```

---

## Usage Guidelines

- Always apply over image content — never over solid colour backgrounds
- `Primary` (bottom-up) is the default for card and hero text overlays
- `ModalBackground` is the only overlay used for non-image contexts (modal scrims)
- Overlay opacity must ensure WCAG AA contrast for any text placed on top
- Do not stack multiple overlays — use a single variant appropriate to the text position

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-overlay.md`
2. **Gradient base** — currently uses `{P.Color.Neutral.Black}` for all variants. For brands with coloured overlays (e.g. Inter Miami's pink-tinted overlays), update the gradient base colour in the Semantic layer
3. **ModalBackground opacity** — `{P.Color.Opacity.Default.50}` (50%); some brands use 60–70% for stronger scrims
