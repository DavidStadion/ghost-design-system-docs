---
id: ghost-core-colours
name: Colours
category: colours
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 1:10
figma_page: "- Colours"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Colours

The full colour palette of the Ghost design system. All colours are defined as design tokens in Tokens Studio and flow through three layers: **Primitive** (raw hex values) → **Semantic** (purpose-mapped aliases) → **Component** (component-specific usage). The Figma Colours page is a visual reference — actual hex values live in the token source.

---

## Colour Architecture

```
Primitive tokens         → raw hex values (e.g. P.Color.Red.500 = #E53935)
      ↓
Semantic tokens          → purpose aliases (e.g. S.Color.Feedback.Error.Default = {P.Color.Red.500})
      ↓
Component tokens         → component-specific (e.g. C.Color.CommonButton.Danger.* = {S.Color.Feedback.Error.*})
```

---

## Colour Sections

### Primary Colour

The brand's primary identity colour. Drives all primary interactive elements — buttons, links, focus rings, active states.

| Token                          | Usage                                |
|-------------------------------|--------------------------------------|
| `{P.Color.Primary.*}`          | Primitive primary palette (50–900)   |
| `{S.Color.Interaction.Default.Primary.*}` | Semantic primary interactive |
| `{S.Color.Brand.Primary}`      | Top-level brand primary reference    |

> For Ghost base, the primary colour is a placeholder. Each brand fork sets its own primary in the Primitive layer.

---

### Secondary Colour

The brand's secondary/accent colour. Used for secondary buttons, highlights, complementary accents.

| Token                          | Usage                                |
|-------------------------------|--------------------------------------|
| `{P.Color.Secondary.*}`        | Primitive secondary palette (50–900) |
| `{S.Color.Brand.Secondary}`    | Top-level brand secondary reference  |

---

### Neutral Colours

Greys used for text, borders, backgrounds, and surfaces. Neutral colours are the most heavily used tokens across the system.

| Token                          | Usage                                 |
|-------------------------------|---------------------------------------|
| `{P.Color.Neutral.0}`          | White — `#FFFFFF`                     |
| `{P.Color.Neutral.50}`         | Near-white surface                    |
| `{P.Color.Neutral.100}`        | Light background                      |
| `{P.Color.Neutral.200}`        | Subtle border                         |
| `{P.Color.Neutral.300}`        | Disabled border / muted text          |
| `{P.Color.Neutral.500}`        | Placeholder / subtle text             |
| `{P.Color.Neutral.700}`        | Body text                             |
| `{P.Color.Neutral.900}`        | Headings / emphasis                   |
| `{P.Color.Neutral.1000}`       | Black — `#000000`                     |

---

### System Colours

Functional colours for feedback states. Not brand colours — should remain consistent across brand forks for accessibility and convention.

| Colour       | Default                          | Inverse                          |
|--------------|----------------------------------|----------------------------------|
| **Success**  | `{S.Color.Feedback.Success.*}`   | Inverse surface variant          |
| **Error**    | `{S.Color.Feedback.Error.*}`     | Inverse surface variant          |
| **Warning**  | `{S.Color.Feedback.Warning.*}`   | Inverse surface variant          |
| **Info**     | `{S.Color.Feedback.Info.*}`      | Inverse surface variant          |

---

### Primary Tints

Lighter variations of the primary colour, used for hover states, selected backgrounds, and subtle accents.

| Tint Level   | Token                         | Usage                         |
|--------------|-------------------------------|-------------------------------|
| Tint-1       | `{P.Color.Primary.100}`       | Lightest — selected background |
| Tint-2       | `{P.Color.Primary.200}`       | Hover state background        |

---

### Primary Shades

Darker variations of the primary colour, used for pressed states, dark surface accents.

| Shade Level  | Token                         | Usage                         |
|--------------|-------------------------------|-------------------------------|
| Shade-1      | `{P.Color.Primary.700}`       | Pressed/active state          |
| Shade-2      | `{P.Color.Primary.900}`       | Darkest — dark surface accent |

---

### Secondary Tints & Shades

Follows the same pattern as primary tints and shades, mapped to `{P.Color.Secondary.*}` tokens.

---

### Gradients

Gradient tokens used for image overlays, hero backgrounds, and branded sections.

| Gradient          | Usage                                            |
|-------------------|--------------------------------------------------|
| `{S.Color.Gradient.Primary}`   | Brand primary gradient (left to right) |
| `{S.Color.Gradient.Overlay}`   | Dark-to-transparent overlay on images  |
| `{S.Color.Gradient.Surface}`   | Subtle surface gradient for cards      |

---

## ColourWays

The system supports multiple **ColourWays** — theme variants applied at page/section level:

| ColourWay     | Description                                     |
|---------------|-------------------------------------------------|
| `Default`     | Light surface — standard reading environment    |
| `Inverse`     | Dark surface — inverted text and icon colours   |
| `Base-1`      | Neutral mid-tone                                |
| `Base-2`      | Slightly darker neutral                         |
| `ColourSet-1` through `ColourSet-6` | Brand accent palettes — configurable per brand |

---

## Semantic Text Colour Tokens (key references)

| Token                              | Usage                         |
|------------------------------------|-------------------------------|
| `{S.Color.Text.Default.Emphasis}`  | Headings, primary text        |
| `{S.Color.Text.Default.Main}`      | Body text                     |
| `{S.Color.Text.Default.Subtle}`    | Meta text, captions           |
| `{S.Color.Text.Inverse.Main}`      | Text on dark surfaces         |
| `{S.Color.Text.Disabled}`          | Disabled state text           |

---

## Semantic Background Colour Tokens (key references)

| Token                               | Usage                          |
|-------------------------------------|-------------------------------|
| `{S.Color.Background.Default.*}`    | Page / default backgrounds     |
| `{S.Color.Background.Surface.*}`    | Cards, panels                  |
| `{S.Color.Background.Overlay.*}`    | Modal scrims, badges           |
| `{S.Color.Background.Inverse.*}`    | Dark-surface backgrounds       |

---

## Semantic Border Colour Tokens (key references)

| Token                          | Usage                         |
|-------------------------------|-------------------------------|
| `{S.Color.Border.Default.*}`   | Standard borders              |
| `{S.Color.Border.Emphasis.*}`  | High-emphasis borders         |
| `{S.Color.Focus.*}`            | Focus ring colour             |

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-colours.md`
2. **Primary colour** — set `{P.Color.Primary.*}` in the Primitive token layer to the brand's primary hex scale
3. **Secondary colour** — set `{P.Color.Secondary.*}` similarly
4. **Neutral palette** — rarely changed; only override if the brand uses warm or cool neutrals
5. **System colours** — only change if brand palette requires it (e.g. brand red conflicts with error red)
6. **ColourSet-1..6** — configure accent palettes for section-level theming
7. All Semantic and Component tokens inherit automatically — no further changes needed once Primitive is set
