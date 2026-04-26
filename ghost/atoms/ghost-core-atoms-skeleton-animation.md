---
id: ghost-core-atoms-skeleton-animation
name: Skeleton Animation
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22628:709229
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Skeleton Animation

A shimmer/pulse loading placeholder shown while content is fetching. Replaces empty containers during data load — preventing layout shift and communicating that content is on its way. More informative than a spinner because it mirrors the shape of the content it represents.

---

## Sizes

| Property | Value  | Notes                                      |
|----------|--------|--------------------------------------------|
| Height   | 32px   | Standard bar height (master component)     |
| Width    | 320px  | Reference width — scales to container      |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `onLight` | Used on light/white backgrounds           |
| `onDark`  | Used on dark/brand-coloured backgrounds   |

---

## Loop States

| State  | Description                                    |
|--------|------------------------------------------------|
| `Start`| Beginning of shimmer animation cycle           |
| `End`  | End of shimmer animation cycle                 |

> In code, the shimmer is a CSS keyframe animation between Start and End states. Both states are documented in Figma to define the colour range.

---

## Anatomy

```
┌──────────────────────────────────────────────┐  ← 32px bar
│  ░░░░▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░  │  ← Shimmer sweep (animated)
└──────────────────────────────────────────────┘
```

Composed into layout-matching skeletons:
```
┌───────────────────────────────────────┐
│  [Image skeleton 16×9]                │
├───────────────────────────────────────┤
│  [Title bar — full width]             │
│  [Body bar — 80% width]               │
│  [Body bar — 60% width]               │
└───────────────────────────────────────┘
```

---

## Usage Guidelines

- Match the skeleton layout to the actual content layout — use the same spacing, proportions, and number of elements
- Show skeleton for a maximum of 3 seconds — if content hasn't loaded, show an error state instead
- Never show both skeleton and content simultaneously
- Use `onLight` for pages with white/light backgrounds, `onDark` for dark hero areas or dark-mode

**Accessibility:**
- `aria-busy="true"` on the loading container
- `aria-label="Loading content"` on the skeleton wrapper
- Remove/hide skeleton and set `aria-busy="false"` when content loads

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-skeleton-animation.md`
2. **Shimmer colour** — update the Start/End colour values in the Semantic layer; typically subtle grey tones on light, subtle dark tones on dark
3. **Animation speed** — shimmer duration is a code-level constant (typically 1.5s); document brand preference here if it differs from default
4. **onDark variant** — particularly important for brands with dark hero sections or dark mode support
