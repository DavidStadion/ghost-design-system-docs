---
id: ghost-core-dropdowns-filter-dropdown
name: Filter Dropdown
category: dropdowns
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22303:1910639
figma_page: "- Dropdowns"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Filter Dropdown

A specialised dropdown control used in filter bars — tighter than the standard Dropdown, designed to sit inline with other filter controls. Contains a label, optional filter icon, and chevron. Often appears as a row of multiple Filter Dropdowns above a Card Grid or Paginated List.

---

## Sizes

| Breakpoint | Width  | Height | Notes                          |
|------------|--------|--------|--------------------------------|
| `X-Large`  | 238px  | 36px   | Desktop inline filter          |
| `Small`    | —      | 36px   | Mobile — full width or stacked |

### Sub-component

| Component                | Width  | Height | Description           |
|--------------------------|--------|--------|-----------------------|
| `Filter-DropDown-Trigger`| 123px  | 36px   | Trigger button only   |
| `DropDown` (inner)       | 184px  | 36px   | Full trigger with label|

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Inverse` | Documented on dark background — verify if Default exists |

---

## Anatomy

```
Filter bar:
[ All Competitions ▾ ]  [ Season ▾ ]  [ Home/Away ▾ ]

Trigger detail:
[ ≡ Filter label  ▾ ]
  ↑
  Icon-Core/Filter (optional prefix)
```

---

## Colour Tokens

Inherits from the standard `Dropdown` token path with the `Form.InputField` token set for the input-style appearance.

Token path: `C.Color.Form.InputField.Default.{Property}.{State}`

---

## Usage Guidelines

- Use in filter bars above content lists, search results, and fixture tables
- Typically 2–4 Filter Dropdowns in a row — more than 4 should use an advanced filter panel instead
- On mobile, filter bar may collapse into a single "Filter" button that opens a full-screen filter panel
- Active/applied filter state should be visually distinct (e.g. brand-coloured border or background)

**Accessibility:**
- Same ARIA requirements as standard Dropdown
- Filter bar container: `role="search"` or `role="group"` with `aria-label="Filter results"`

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-dropdowns-filter-dropdown.md`
2. **Active filter indicator** — document how applied filters are shown (colour, icon, count badge)
3. **Mobile behaviour** — confirm whether brand uses collapsed filter button or stacked filter rows on mobile
4. **Colour** — update via Form token set and Dropdown token set in Semantic layer
