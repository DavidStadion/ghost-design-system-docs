---
id: ghost-core-grids-list-no-results
name: List — No Results
category: grids-and-lists
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22993:152717
figma_page: " - Grids and Lists"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# List — No Results

The empty state shown when a list, search, or filtered view returns no content. Replaces the list area entirely — communicates the empty state clearly and guides the user towards a next action.

---

## Dimensions

| Variant            | Width  | Height |
|--------------------|--------|--------|
| X-Large — Inverse  | 1264px | 184px  |
| Small — Inverse    | 296px  | 184px  |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Inverse` | On dark/brand-coloured background         |

> Currently documented with `Inverse` ColourWay. Confirm if a `Default` (light background) variant exists or is needed.

---

## Breakpoints

| Breakpoint | Token key  |
|------------|------------|
| Mobile     | `Small`    |
| Desktop    | `X-Large`  |

---

## Anatomy

```
┌───────────────────────────────────────────────┐
│  [Icon / Illustration]                        │
│  No results found                             │  ← Primary message
│  Try adjusting your search or filters         │  ← Secondary guidance
└───────────────────────────────────────────────┘
```

Optional CTA:
```
│  [Clear filters]  or  [Browse all content]    │
```

---

## Content Guidelines

| Element          | Guidance                                              |
|------------------|-------------------------------------------------------|
| Primary message  | "No results found" — clear, factual, not apologetic  |
| Secondary text   | Actionable guidance — what can the user do next?     |
| CTA              | "Clear filters", "Search again", "Browse all [type]" |
| Icon             | Neutral — magnifying glass, empty box, or similar    |

**Tone:**
- Be direct — "No results" not "Oops! We couldn't find anything"
- Always give a next step — never a dead end

---

## Tokens

No Results uses Semantic tokens directly:

| Element        | Token                               |
|----------------|-------------------------------------|
| Primary text   | `{S.Color.Text.Inverse.Main}`       |
| Secondary text | `{S.Color.Text.Inverse.Subtle}`     |
| Icon           | `{S.Color.Fill.Inverse.Emphasis}`   |

---

## Usage Guidelines

- Show No Results whenever a list, search, or filter returns 0 items
- Always offer a clear next action — never leave the user stranded
- Do not show No Results during loading — show Skeleton Animation instead
- Do not show No Results for errors — show an appropriate error state instead

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-grids-list-no-results.md`
2. **ColourWay** — confirm if brand needs both Default and Inverse variants; add if missing
3. **Illustration** — some brands use a branded illustration instead of an icon; document asset here
4. **Messaging** — update tone and wording to match brand voice guidelines
