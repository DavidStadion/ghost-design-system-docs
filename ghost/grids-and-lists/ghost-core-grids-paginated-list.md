---
id: ghost-core-grids-paginated-list
name: Paginated List
category: grids-and-lists
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22964:36165
figma_page: " - Grids and Lists"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Paginated List

A content list pattern with integrated pagination controls. Used for fixture lists, results tables, standings, and any ordered sequence of content that benefits from explicit page navigation over infinite scroll.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 3780px |
| Height   | 8283px (multiple breakpoint and state configurations) |

---

## States

| State        | Description                                                |
|--------------|------------------------------------------------------------|
| Default      | List with content and pagination controls                  |
| `No Results` | Empty state — no content matches filters/query (1264 × 376px on XL) |

---

## Breakpoints

| Breakpoint | Token key  |
|------------|------------|
| Mobile     | `Small`    |
| Desktop    | `X-Large`  |

---

## Sub-Components

| Component    | File reference                              |
|--------------|---------------------------------------------|
| List items   | Varies by content type (article, fixture, result) |
| Pagination   | `ghost-core-controls-pagination.md`         |
| No Results   | `ghost-core-grids-list-no-results.md`       |

---

## Anatomy

```
┌──────────────────────────────────────────┐
│  [Filter bar / Sort controls]            │  ← Optional
├──────────────────────────────────────────┤
│  [List item]                             │
│  [List item]                             │
│  [List item]                             │
│  [List item]                             │
│  [List item]                             │
│  ...                                     │
├──────────────────────────────────────────┤
│  [‹]  1  2  3  ...  12  [›]  Page 1/12  │  ← Pagination
└──────────────────────────────────────────┘
```

No Results state:
```
┌──────────────────────────────────────────┐
│  [Icon]  No results found                │
│  Try adjusting your filters              │
└──────────────────────────────────────────┘
```

---

## Usage Guidelines

- Use Paginated List over infinite scroll when: content order matters (fixture dates), users need to orient themselves (page 3 of 12), or SEO benefits from paginated URLs
- Use infinite scroll when: content is browsable and order is less critical (news feed)
- Default page size: 10 or 20 items — confirm per brand/content type
- Always show total count ("Showing 1–20 of 156 results")

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-grids-paginated-list.md`
2. **Pagination style** — driven by `ghost-core-controls-pagination.md` — update that file for brand-specific changes
3. **No Results state** — update illustration/icon and messaging via content tokens in Semantic layer
4. **Page size** — document brand-preferred default page size here
