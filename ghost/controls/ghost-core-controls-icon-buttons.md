---
id: ghost-core-controls-icon-buttons
name: Icon Buttons
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:755563
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Icon Buttons

A square interactive control containing a single icon — no label. Used for compact, universally-understood actions (menu, close, search, share). Supports multiple colour ways and four interaction states.

**Key difference from Common Buttons:** Icon Buttons have no Level (Primary/Secondary/Tertiary). Hierarchy is expressed through ColourWay selection instead.

---

## Sizes

| Size    | Button     | Icon       | Notes                        |
|---------|------------|------------|------------------------------|
| Small   | 32 × 32px  | 16 × 16px  | Tight layouts, toolbars      |
| Default | 36 × 36px  | 16–20px    | Standard use                 |
| Large   | 40 × 40px  | 24 × 24px  | Touch-first, prominent actions |

> Touch target: wrap with a 48px frame for accessibility compliance (`{P.Size.Button.TouchTarget}`).

---

## Border Radius

All sizes share a single border radius token.

| Token                              | Resolves to              | Value |
|------------------------------------|--------------------------|-------|
| `{C.BorderRadius.IconButton}`      | `{S.BorderRadius.Small}` → `{P.BorderRadius.200}` | `2px` |

> For a new brand using circular icon buttons (e.g. Inter Miami), override to `{S.BorderRadius.Full}` → `999px`.

---

## Colour Ways

| ColourWay        | Description                                                       |
|------------------|-------------------------------------------------------------------|
| `Neutral-Default`| Neutral icon on a light/standard background. Most common usage.  |
| `Neutral-Inverse`| Neutral icon on a dark/brand background.                         |
| `Default`        | Brand-coloured, on a light background.                           |
| `Inverse`        | Brand-coloured, on a dark/brand background.                      |
| `ColorSet-1..6`  | Configurable accent sets — mapped per brand in Semantic layer.   |

---

## States

| State      | Description                                        |
|------------|----------------------------------------------------|
| `Enabled`  | Default interactive state                          |
| `Hover`    | Cursor over the button                             |
| `Active`   | Button is being pressed                            |
| `Disabled` | Non-interactive. No pointer events. Reduced opacity.|

---

## Colour Tokens

Token path: `C.Color.IconButton.{ColourWay}.{Property}.{State}`

### Properties

| Property              | Description                                            |
|-----------------------|--------------------------------------------------------|
| `Icon`                | Icon colour                                            |
| `Icon-Background`     | Background fill directly behind the icon               |
| `Icon-Border`         | Border around the icon area                            |
| `Container-Background`| Outer button background fill                           |
| `Container-Border`    | Outer button border — transparent by default           |
| `Contents-Background` | Inner content area background — transparent by default |
| `Contents-Border`     | Inner content area border — transparent by default     |

> `Container-Border`, `Contents-Background`, and `Contents-Border` all default to `{S.Color.Border.HoldingColour.FullyTransparent}` — they hold space in the token structure but render invisible. Override only when a variant needs a visible border.

### Example — Neutral-Default

| Property               | State    | Token                                                                      | Resolves to                                                              |
|------------------------|----------|----------------------------------------------------------------------------|--------------------------------------------------------------------------|
| `Icon`                 | Enabled  | `{C.Color.IconButton.Neutral-Default.Icon.Enabled}`                        | `{S.Color.Interaction.Neutral.Default.Primary.Icon.Enabled}`             |
| `Icon`                 | Hover    | `{C.Color.IconButton.Neutral-Default.Icon.Hover}`                          | `{S.Color.Interaction.Neutral.Default.Primary.Icon.Hover}`               |
| `Icon`                 | Active   | `{C.Color.IconButton.Neutral-Default.Icon.Active}`                         | `{S.Color.Interaction.Neutral.Default.Primary.Icon.Active}`              |
| `Icon`                 | Disabled | `{C.Color.IconButton.Neutral-Default.Icon.Disabled}`                       | `{S.Color.Interaction.Neutral.Default.Primary.Icon.Disabled}`            |
| `Icon-Background`      | Enabled  | `{C.Color.IconButton.Neutral-Default.Icon-Background.Enabled}`             | `{S.Color.Interaction.Neutral.Default.Primary.Icon-Background.Enabled}`  |
| `Icon-Background`      | Hover    | `{C.Color.IconButton.Neutral-Default.Icon-Background.Hover}`               | `{S.Color.Interaction.Neutral.Default.Primary.Icon-Background.Hover}`    |
| `Container-Background` | Enabled  | `{C.Color.IconButton.Neutral-Default.Container-Background.Enabled}`        | `{S.Color.Interaction.Neutral.Default.Primary.Background.Enabled}`       |
| `Container-Border`     | All      | `{C.Color.IconButton.Neutral-Default.Container-Border.*}`                  | `{S.Color.Border.HoldingColour.FullyTransparent}` — always transparent  |

---

## Anatomy

```
┌──────────────────┐  ← Container (Container-Background, Container-Border)
│  ┌────────────┐  │  ← Icon-Background, Icon-Border
│  │    Icon    │  │  ← Icon (SVG/vector, Icon colour token)
│  └────────────┘  │
└──────────────────┘
```

- No label — icon must be universally understood or accompanied by a tooltip
- Icon slot is centred horizontally and vertically within the container
- Icon size scales with button size (16px Small, 16–20px Default, 24px Large)

---

## Usage Guidelines

**Use Icon Buttons when:**
- The action is universally understood (close ✕, menu ☰, search ⌕, share)
- Space is constrained (toolbars, navigation bars, card overlays)
- The action is secondary to the primary content

**Use Common Buttons instead when:**
- The action needs a text label to be understood
- The action is a primary CTA
- Accessibility or first-time user experience requires explicit labelling

**Accessibility:**
- Always provide an `aria-label` — the button has no visible text
- Ensure the 48px touch target frame is applied on mobile (`{P.Size.Button.TouchTarget}`)
- Disabled state must suppress pointer events in code, not just reduce opacity

---

## Variants Matrix

```
ColourWay: Neutral-Default | Neutral-Inverse | Default | Inverse | ColorSet-1..6
State:     Enabled | Hover | Active | Disabled
Size:      Small | Default | Large
```

Total: **10 ColourWays × 4 States × 3 Sizes = 120 variants**

---

## Theming / Cloning Guide

To create a new brand variant (e.g. `inter-miami-core-controls-icon-buttons`):

1. **Duplicate this file** → rename to `{brand}-core-controls-icon-buttons.md`
2. **Border radius** — Inter Miami uses rounded/pill style: change `{C.BorderRadius.IconButton}` → `{S.BorderRadius.Full}` (999px). This makes icon buttons circular.
3. **Colour ways** — remap `{S.Color.Interaction.Neutral.*}` and `{S.Color.Interaction.Default.*}` to the new brand's palette in the Semantic token layer.
4. **Icon size** — if the brand uses a different icon grid (e.g. 20px base instead of 16px), update sizes at the Primitive level.
5. `Container-Border` defaults to transparent across all states — override in Semantic if the new brand requires bordered icon buttons.
