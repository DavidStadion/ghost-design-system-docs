---
id: ghost-core-tables-rte-table
name: RTE Table
category: tables
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22289:304605
figma_page: "- Tables"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# RTE Table

The full table assembly — composed of `RTE Table Header` and `RTE Table Cells`. Used within Rich Text Editor article body content for data display: standings, stats, comparisons, schedules. This is the complete table component as it appears in editorial output.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 1828px |
| Height   | 5628px (multiple configurations) |

### Sub-component sizes

| Component              | Size       | Description                    |
|------------------------|------------|--------------------------------|
| `RTETable-HeaderRow`   | 296 × 48px | Header row at Small breakpoint |
| `RTETable-HeaderCell`  | 96 × 48px  | Individual header cell         |
| `RTETable-HeaderCell-Master` | 96 × 48px | Master component            |
| Full table (Small)     | 296 × 432px| Mobile table configuration     |

---

## Composition

| Component          | File reference                              |
|--------------------|---------------------------------------------|
| Header row         | `ghost-core-tables-rte-table-header.md`     |
| Data cells         | `ghost-core-tables-rte-table-cells.md`      |

---

## Breakpoints

| Breakpoint | Behaviour                                            |
|------------|------------------------------------------------------|
| `Small`    | Horizontal scroll — table wider than viewport scrolls |
| `X-Large`  | Full table visible — no horizontal scroll needed     |

---

## Anatomy

```
┌────────────────────────────────────────────────────┐
│  Col A        │  Col B        │  Col C        │   │  ← RTETable-HeaderRow
├───────────────┼───────────────┼───────────────┼───┤
│  Data         │  Data         │  Data         │   │  ← Data rows
│  Data         │  Data         │  Data         │   │
│  Data         │  Data         │  Data         │   │
└───────────────┴───────────────┴───────────────┴───┘
```

Mobile (horizontal scroll):
```
┌─────────────────────────────────┐ ····
│  Col A  │  Col B  │  Col C  │  ← Scrolls right
├─────────┼─────────┼─────────┤
│  Data   │  Data   │  Data   │
└─────────┴─────────┴─────────┘
```

---

## Usage Guidelines

- RTE Tables are inserted by editorial staff via CMS — design system defines style only
- Keep tables simple: maximum 6–8 columns on desktop
- On mobile, allow horizontal scroll — do not collapse or stack table cells (loses data integrity)
- Tables in article body should be preceded by a brief explanatory sentence
- Do not use tables for layout — only for tabular data

**Accessibility:**
- Full `<table>` semantics: `<thead>`, `<tbody>`, `<th>` with `scope`, `<td>`
- `caption` element for table description (may be visually hidden)
- Horizontal scroll container: `tabindex="0"` so keyboard users can scroll it

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-tables-rte-table.md`
2. Visual tokens are in the Header and Cells files — update those for brand changes
3. **Mobile scroll indicator** — some brands add a visual cue (gradient fade at right edge) to indicate scrollable table; document here
