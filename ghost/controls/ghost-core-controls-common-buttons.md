---
id: ghost-core-controls-common-buttons
name: Common Buttons
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22554:62581
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Common Buttons

The primary interactive control for triggering actions. Supports three levels (Primary, Secondary, Tertiary), three sizes (Small, Default, Large), multiple colour ways, and four interaction states.

---

## Sizes

| Size    | Height | Touch Target      | Token reference                        |
|---------|--------|-------------------|----------------------------------------|
| Small   | 32px   | 48px (recommended)| `{P.Size.Button.TouchTarget}`         |
| Default | 40px   | 40px (minimum)    | `{P.Size.Button.MinimumTouchTarget}`  |
| Large   | 44px   | 48px (recommended)| `{P.Size.Button.TouchTarget}`         |

---

## Border Radius

All sizes share the same border radius.

| Token                          | Resolves to              | Value |
|-------------------------------|--------------------------|-------|
| `{C.BorderRadius.CommonButton.Small}`   | `{S.BorderRadius.Small}` → `{P.BorderRadius.200}` | `2px` |
| `{C.BorderRadius.CommonButton.Default}` | `{S.BorderRadius.Small}` → `{P.BorderRadius.200}` | `2px` |
| `{C.BorderRadius.CommonButton.Large}`   | `{S.BorderRadius.Small}` → `{P.BorderRadius.200}` | `2px` |

> To change the button shape (e.g. pill buttons for a new brand), update `{S.BorderRadius.Small}` or override `{C.BorderRadius.CommonButton.*}`.

---

## Colour Ways

| ColourWay    | Description                                                  |
|--------------|--------------------------------------------------------------|
| `Default`    | Standard brand palette — used on light backgrounds           |
| `Inverse`    | Flipped palette — used on dark/brand-coloured backgrounds    |
| `Base-1`     | Neutral base palette variant 1                               |
| `Base-2`     | Neutral base palette variant 2                               |
| `ColourSet-1`| Configurable accent colour set 1                             |
| `ColourSet-2`| Configurable accent colour set 2                             |
| `ColourSet-3`| Configurable accent colour set 3                             |
| `ColourSet-4`| Configurable accent colour set 4                             |
| `ColourSet-5`| Configurable accent colour set 5                             |
| `ColourSet-6`| Configurable accent colour set 6                             |

---

## Levels

| Level       | Usage                                                        |
|-------------|--------------------------------------------------------------|
| `Primary`   | Main call-to-action. Highest visual weight.                  |
| `Secondary` | Supporting action. Medium visual weight.                     |
| `Tertiary`  | Low-priority or ghost action. Lowest visual weight.          |

---

## States

| State      | Description                                      |
|------------|--------------------------------------------------|
| `Enabled`  | Default interactive state                        |
| `Hover`    | Cursor over the button                           |
| `Active`   | Button is being pressed                          |
| `Disabled` | Non-interactive. Reduced opacity, no pointer.    |

---

## Colour Tokens

Tokens follow the path: `C.Color.CommonButton.{ColourWay}.{Level}.{Property}.{State}`

### Properties per level/state

| Property              | Description                                       |
|-----------------------|---------------------------------------------------|
| `Label`               | Text colour                                       |
| `Icon`                | Icon colour                                       |
| `Icon-Background`     | Background behind icon slot                       |
| `Icon-Border`         | Border around icon slot                           |
| `Container-Background`| Main button background fill                       |
| `Container-Border`    | Main button border                                |
| `Contents-Background` | Inner content area background (if applicable)     |
| `Contents-Border`     | Inner content area border (if applicable)         |

### Example — Default › Primary

| Property               | State     | Token                                                                 | Resolves to                          |
|------------------------|-----------|-----------------------------------------------------------------------|--------------------------------------|
| `Label`                | Enabled   | `{C.Color.CommonButton.Default.Primary.Label.Enabled}`                | `{S.Color.Interaction.Default.Primary.Label.Enabled}` → `{S.Color.Text.Inverse.Main}` |
| `Label`                | Hover     | `{C.Color.CommonButton.Default.Primary.Label.Hover}`                  | `{S.Color.Interaction.Default.Primary.Label.Hover}` → `{S.Color.Text.Inverse.Main}` |
| `Label`                | Active    | `{C.Color.CommonButton.Default.Primary.Label.Active}`                 | `{S.Color.Interaction.Default.Primary.Label.Active}` → `{S.Color.Text.Inverse.Main}` |
| `Label`                | Disabled  | `{C.Color.CommonButton.Default.Primary.Label.Disabled}`               | `{S.Color.Interaction.Default.Primary.Label.Disabled}` |
| `Container-Background` | Enabled   | `{C.Color.CommonButton.Default.Primary.Container-Background.Enabled}` | `{S.Color.Interaction.Default.Primary.Container-Background.Enabled}` |
| `Container-Background` | Hover     | `{C.Color.CommonButton.Default.Primary.Container-Background.Hover}`   | `{S.Color.Interaction.Default.Primary.Container-Background.Hover}` |
| `Container-Background` | Active    | `{C.Color.CommonButton.Default.Primary.Container-Background.Active}`  | `{S.Color.Interaction.Default.Primary.Container-Background.Active}` |
| `Container-Background` | Disabled  | `{C.Color.CommonButton.Default.Primary.Container-Background.Disabled}`| `{S.Color.Interaction.Default.Primary.Container-Background.Disabled}` |

---

## Variants Matrix

Full variant count: **10 ColourWays × 3 Levels × 4 States = 120 variants**

```
ColourWay: Default | Inverse | Base-1 | Base-2 | ColourSet-1..6
Level:     Primary | Secondary | Tertiary
State:     Enabled | Hover | Active | Disabled
Size:      Small | Default | Large
```

---

## Anatomy

```
┌─────────────────────────────────────────────┐  ← Container (Container-Background, Container-Border)
│  [Icon-slot]   Label Text   [Icon-slot]     │  ← Contents (Label, Icon, Icon-Background, Icon-Border)
└─────────────────────────────────────────────┘
```

- Left and right icon slots are optional
- Label is always present
- Icon slots use independent background and border tokens, allowing split-colour buttons

---

## Spacing

Spacing uses the `{S.Spacer.*}` scale, which maps to `{P.Size.*}`:

| P.Size step | Value |
|-------------|-------|
| `3`         | 4px   |
| `4`         | 8px   |
| `5`         | 12px  |
| `6`         | 16px  |
| `7`         | 20px  |
| `8`         | 24px  |

---

## Theming / Cloning Guide

To create a new brand variant of this component (e.g. `casper-core-controls-common-buttons`):

1. **Duplicate this file** → rename to `{brand}-core-controls-common-buttons.md`
2. **Swap the Semantic colour layer** — the component tokens all point to `{S.Color.Interaction.*}`. Change those Semantic tokens to resolve to the new brand's primitive palette.
3. **Border radius** — if the new brand uses pill buttons, change `{S.BorderRadius.Small}` → `{S.BorderRadius.Full}` (resolves to `999px`).
4. **Sizing** — heights are defined in Figma; if resizing, update `Small/Default/Large` values in the component.
5. The `ColourSet-1..6` slots are brand-configurable — map them to the new brand's accent colours in the Semantic layer.

---

## Notes

- All three button sizes share the same border radius token, making global shape changes a single token edit.
- The `TouchTarget` (48px) is larger than the visible button — apply it to a wrapping frame for accessibility compliance.
- `Disabled` state should always suppress pointer events in code, regardless of visual opacity.
