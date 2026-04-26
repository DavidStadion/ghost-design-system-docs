---
id: ghost-core-tables-rte-table-header
name: RTE Table — Header
category: tables
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22287:286747
figma_page: "- Tables"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# RTE Table — Header

The header row component for Rich Text Editor (RTE) tables. Used inside article body content to label data columns. Always the first row of a table — defines column context for all data rows below.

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

RTE Table Header uses Semantic tokens — no dedicated Component token:

| Element          | Token                               | Usage                     |
|------------------|-------------------------------------|---------------------------|
| Header text      | `{S.Color.Text.Default.Emphasis}`   | Column heading labels     |
| Cell background  | `{S.Color.Background.Default.*}`    | Header row background (typically distinct from body cells) |
| Cell border      | `{S.Color.Border.Default.*}`        | Cell dividers             |

---

## Anatomy

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│  Column A    │  Column B    │  Column C    │  Column D    │  ← Header row (48px)
├──────────────┼──────────────┼──────────────┼──────────────┤
│  Data cell   │  Data cell   │  Data cell   │  Data cell   │
└──────────────┴──────────────┴──────────────┴──────────────┘
```

---

## Usage Guidelines

- Always use a header row in data tables — required for accessibility
- Header text should be concise (1–3 words per column)
- On mobile (`Small`), tables may scroll horizontally — the header scrolls with the table
- Do not use bold in body cells — bold is reserved for header row only

**Accessibility:**
- `<thead>` with `<th scope="col">` for each header cell
- `role="columnheader"` if using ARIA table semantics
- Header must always be present — do not omit for stylistic reasons

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-tables-rte-table-header.md`
2. **Header background** — typically a tinted version of the surface or brand primary tint; update in Semantic layer
3. **Typography weight** — header is typically Bold/SemiBold; controlled via typography token scale
