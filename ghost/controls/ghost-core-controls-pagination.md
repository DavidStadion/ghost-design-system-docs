---
id: ghost-core-controls-pagination
name: Pagination
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22069:544343
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Pagination

A row of navigation controls for moving through multi-page content lists. Composed of four sub-component types: navigation paddles (arrows), page numerals, ellipses (overflow indicator), and page count. All items are 40 × 40px.

---

## Sub-Component Types

| Type        | Size       | Description                                         |
|-------------|------------|-----------------------------------------------------|
| `Icon`      | 40 × 40px  | Arrow paddle — previous/next navigation             |
| `Numeral`   | 40 × 40px  | Individual page number button                       |
| `Ellipses`  | 40 × 40px  | `...` indicator — collapsed page range              |
| `PageCount` | 76 × 40px  | Text display only — "Page 2 of 12" (non-interactive)|

---

## Colour Ways

| ColourWay | Description                              |
|-----------|------------------------------------------|
| `Default` | On light/neutral background              |
| `Inverse` | On dark/brand-coloured background        |

---

## Colour Tokens

Token path: `C.Color.Pagination.{ColourWay}.{SubComponent}.{Property}.{State}`

| Sub-component | Properties                          |
|---------------|-------------------------------------|
| `Paddle`      | Icon, Icon-Background, Container-Background, Container-Border |
| `Numeral`     | Label, Background, Border           |

---

## States

| State      | Applied to           | Description                               |
|------------|----------------------|-------------------------------------------|
| `Enabled`  | Paddle, Numeral      | Default interactive state                 |
| `Hover`    | Paddle, Numeral      | Cursor over                               |
| `Active`   | Numeral              | Currently selected page                   |
| `Disabled` | Paddle               | First/last page — no more items           |

---

## Anatomy

```
[‹]  1  2  3  ...  12  [›]
 ↑   ↑              ↑   ↑
Icon Numeral     Ellipses Icon
```

Full example with PageCount:
```
[‹]  1  2  3  ...  12  [›]    Page 2 of 12
```

---

## Usage Guidelines

- Show pagination below content lists and search results
- Always show the first and last page numbers when total pages > 5
- Collapse middle pages with Ellipses when total pages > 7
- PageCount is optional — use when users need precise orientation
- Disable (don't hide) arrow paddles at the start/end of the list

**Accessibility:**
- `aria-label="Pagination"` on the nav wrapper
- `aria-current="page"` on the active numeral
- `aria-disabled="true"` on disabled paddles
- `aria-label="Previous page"` / `aria-label="Next page"` on paddles

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-pagination.md`
2. **Active numeral colour** — typically brand primary; update via `{S.Color.Interaction.*}`
3. **Paddle shape** — inherits from `{C.BorderRadius.NavigationPaddle}` → `{S.BorderRadius.Small}` (2px). For rounded brands, override to `{S.BorderRadius.Full}`
4. **Size** — all items are fixed at 40×40px; adjust only if brand requires a different touch target scale
