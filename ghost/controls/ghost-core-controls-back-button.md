---
id: ghost-core-controls-back-button
name: Back Button
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:756305
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Back Button

A compact navigation control combining a left arrow icon with a text label. Used to navigate the user back to a previous page or parent section. Always directional — never used for forward navigation.

---

## Sizes

| Size    | Width  | Height | Icon       |
|---------|--------|--------|------------|
| Default | 68px   | 32px   | 16 × 16px  |

> Single size only. Width is content-driven (label + icon), 68px reflects the default label length.

---

## Colour Ways

| ColourWay | Description                                        |
|-----------|----------------------------------------------------|
| `Default` | On light/neutral background                        |
| `Inverse` | On dark/brand-coloured background                  |

---

## States

| State    | Description               |
|----------|---------------------------|
| `Enabled`| Default interactive state |
| `Hover`  | Cursor over               |

> No `Active` or `Disabled` state — Back Button is always navigational and always available.

---

## Colour Tokens

Token path: `C.Color.BackButton.{ColourWay}.{Property}.{State}`

| Property         | Description                                      |
|------------------|--------------------------------------------------|
| `Label`          | Text colour                                      |
| `Icon`           | Arrow icon fill                                  |
| `Icon-Background`| Background behind icon — transparent by default  |
| `Icon-Border`    | Border around icon — transparent by default      |
| `Background`     | Overall button background                        |
| `Border`         | Overall button border                            |

---

## Anatomy

```
[← Arrow left 16px]   Label Text
```

- Icon always on the left — never right
- Icon: `Icon-Core/Arrow left`
- Label is typically "Back" but can be contextual (e.g. "Back to News")

---

## Usage Guidelines

**Use Back Button when:**
- The user has navigated into a sub-page or detail view
- The breadcrumb trail would be too complex for the space available
- Mobile navigation needs a single explicit back action

**Do not use when:**
- The browser back button is sufficient
- You need to navigate forward or laterally — use Text Link or Tab instead

**Positioning:**
- Top-left of the content area, above the page title
- Consistent position across all pages that use it

**Accessibility:**
- `aria-label="Back to [section name]"` for screen readers
- Should match browser history navigation behaviour

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-back-button.md`
2. **Colours** — remap `{S.Color.Text.*}` and `{S.Color.Fill.*}` in the Semantic layer
3. **Icon** — always a left arrow; icon size and colour scale with brand icon grid
4. **Width** — 68px is label-dependent; no fixed width token, scales with content
