---
id: ghost-core-tables-rte-table-cells
name: RTE Table — Cells
category: tables
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22289:304485
figma_page: "- Tables"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# RTE Table — Cells

The data cell component for Rich Text Editor (RTE) tables. Used for all non-header rows in an article body table. Supports alternating row colour (zebra striping) for readability.

---

## Sizes

| Property     | Value  | Notes                           |
|--------------|--------|---------------------------------|
| Cell height  | 48px   | Fixed for both breakpoints      |
| Cell width   | 96px   | Reference — scales with content |

---

## Breakpoints

| Breakpoint | Token key  |
|------------|------------|
| Mobile     | `Small`    |
| Desktop    | `X-Large`  |

---

## Tokens

RTE Table Cells use Semantic tokens — no dedicated Component token:

| Element           | Token                               | Usage                          |
|-------------------|-------------------------------------|--------------------------------|
| Cell text         | `{S.Color.Text.Default.Main}`       | Data cell body text            |
| Cell background   | `{S.Color.Background.Default.*}`    | Default row background         |
| Alt row background| `{S.Color.Background.Default.*}`    | Alternating row (zebra stripe) |
| Cell border       | `{S.Color.Border.Default.*}`        | Cell dividers                  |

---

## Anatomy

```
┌──────────────┬──────────────┬──────────────┐
│  Data cell   │  Data cell   │  Data cell   │  ← Row (default bg)
├──────────────┼──────────────┼──────────────┤
│  Data cell   │  Data cell   │  Data cell   │  ← Row (alt bg, zebra)
├──────────────┼──────────────┼──────────────┤
│  Data cell   │  Data cell   │  Data cell   │  ← Row (default bg)
└──────────────┴──────────────┴──────────────┘
```

---

## Usage Guidelines

- Cells should contain short data values — not paragraphs
- Zebra striping improves readability for tables with 5+ rows
- Text alignment: numeric data → right-aligned, text data → left-aligned
- Do not merge cells in RTE table contexts — keep structure simple for CMS editors

**Accessibility:**
- `<tbody>` containing `<tr>` rows with `<td>` cells
- Numeric cells: `role="cell"` with appropriate `headers` attribute linking to column header

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-tables-rte-table-cells.md`
2. **Zebra stripe colour** — subtle tint of surface background; update in Semantic layer
3. **Border style** — some brands prefer borderless rows with zebra only; document preference here
