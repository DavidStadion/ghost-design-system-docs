---
id: ghost-core-atoms-progress-bars
name: Progress Bars
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:755075
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Progress Bars

A thin horizontal bar showing proportional progress or a stat value. Used in player stats (pass accuracy, shot accuracy), match stats (possession), and loading indicators. 4px tall — deliberately minimal.

---

## Sizes

| Property  | Value  |
|-----------|--------|
| Height    | 4px    |
| Width     | Fluid — fills container (360px in artboard reference) |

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
┌──────────────────────────────────────────────┐  ← Track (background)
│  ████████████████░░░░░░░░░░░░░░░░░░░░░░░░░  │
└──────────────────────────────────────────────┘
         Fill (value)           Remaining
```

- **Track** — full-width background bar
- **Fill** — coloured portion representing the value (0–100%)
- Height is fixed at 4px — do not increase

---

## Tokens

Progress Bars use Semantic colour tokens directly — no dedicated Component token set.

| Element  | Token                              | Usage                    |
|----------|------------------------------------|--------------------------|
| Fill     | `{S.Color.Fill.Default.Emphasis}`  | Active/filled portion    |
| Track    | `{S.Color.Background.Default.*}`   | Background/empty portion |

---

## Usage Guidelines

**Use Progress Bars for:**
- Player stat comparisons (e.g. pass accuracy: 87%)
- Match stats (e.g. possession: 58% vs 42%)
- Article read progress (optional, check brand guidelines)

**Rules:**
- Always display the numeric value alongside the bar — bar alone is not accessible
- For comparison stats (two teams), use two bars side by side or mirrored
- Never use for indeterminate loading states — use Skeleton animation instead

**Accessibility:**
- `role="progressbar"` with `aria-valuenow`, `aria-valuemin="0"`, `aria-valuemax="100"`
- `aria-label="Possession: 58%"` (descriptive label)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-progress-bars.md`
2. **Fill colour** — update `{S.Color.Fill.Default.Emphasis}` in Semantic layer to brand primary
3. **Track colour** — update background token for appropriate contrast on new brand's surface
4. **Height** — 4px is intentionally minimal; only change if brand design principles require a thicker bar
