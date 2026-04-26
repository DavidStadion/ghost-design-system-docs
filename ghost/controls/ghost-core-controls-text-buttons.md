---
id: ghost-core-controls-text-buttons
name: Text Buttons
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:755386
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Text Buttons

A label-only interactive control, optionally flanked by directional arrow icons. No background fill or border — the button is purely typographic. Used for inline navigation, secondary actions, and contextual links that need more visual restraint than a Common Button.

---

## Sizes

| Size    | Height | Icon Size | Notes                        |
|---------|--------|-----------|------------------------------|
| Small   | 20px   | 16 × 16px | Tight layouts, captions      |
| Default | 24px   | 20 × 20px | Standard inline use          |
| Large   | 24px   | 20 × 20px | Emphasis contexts            |

---

## Colour Ways

| ColourWay | Description                                        |
|-----------|----------------------------------------------------|
| `Default` | Text in default brand colour, on light background  |
| `Inverse` | Text in inverse colour, on dark/brand background   |

---

## States

| State    | Description                                           |
|----------|-------------------------------------------------------|
| `Enabled`  | Default interactive state                           |
| `Hover`    | Cursor over — label colour holds, underline appears |
| `Active`   | Being pressed                                       |
| `Disabled` | Opacity 30% — `{P.Color.Opacity.Default.30}`        |

---

## Anatomy

```
[← Arrow icon]   Label Text   [Arrow icon →]
```

- Left and right arrow icons are optional
- No container background or border
- Underline applied on hover via text decoration, not a separate element

---

## Colour Tokens

Token path: `C.Color.TextButton.{ColourWay}.{Property}.{State}`

| Property        | Description                                     |
|-----------------|-------------------------------------------------|
| `Label`         | Text colour                                     |
| `Icon`          | Arrow icon fill colour                          |
| `Icon-Background` | Background behind icon — transparent by default |
| `Icon-Border`   | Border around icon — transparent by default     |

### Example — Default

| Property | State    | Token                                          | Resolves to                          |
|----------|----------|------------------------------------------------|--------------------------------------|
| `Label`  | Enabled  | `{C.Color.TextButton.Default.Label.Enabled}`   | `{S.Color.Text.Default.Main}`        |
| `Label`  | Hover    | `{C.Color.TextButton.Default.Label.Hover}`     | `{S.Color.Text.Default.Main}`        |
| `Label`  | Disabled | `{C.Color.TextButton.Default.Label.Disabled}`  | `{P.Color.Opacity.Default.30}`       |
| `Icon`   | Enabled  | `{C.Color.TextButton.Default.Icon.Enabled}`    | `{S.Color.Fill.Default.Emphasis}`    |
| `Icon`   | Disabled | `{C.Color.TextButton.Default.Icon.Disabled}`   | `{P.Color.Opacity.Default.30}`       |

### Example — Inverse

| Property | State    | Token                                          | Resolves to                          |
|----------|----------|------------------------------------------------|--------------------------------------|
| `Label`  | Enabled  | `{C.Color.TextButton.Inverse.Label.Enabled}`   | `{S.Color.Text.Inverse.Main}`        |
| `Label`  | Disabled | `{C.Color.TextButton.Inverse.Label.Disabled}`  | `{P.Color.Opacity.Inverse.30}`       |

---

## Usage Guidelines

**Use Text Buttons when:**
- The action is secondary or tertiary and must not compete with a primary CTA
- The action sits inline within a paragraph or caption
- Space is very constrained and a bordered button would feel heavy

**Do not use when:**
- The action is the primary CTA on a page — use Common Button (Primary)
- The destination is an external URL — use Text Link instead
- The label alone is not enough to communicate the action

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-text-buttons.md`
2. **Label colour** — change `{S.Color.Text.Default.Main}` in the Semantic layer to the new brand's primary text colour
3. **Disabled opacity** — controlled at Primitive level (`{P.Color.Opacity.Default.30}`); adjust if new brand uses a different opacity scale
4. **Hover behaviour** — underline decoration is a code-level pattern, not a token; document in the brand's code standards
