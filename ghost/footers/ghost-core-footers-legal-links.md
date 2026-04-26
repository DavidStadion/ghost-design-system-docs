---
id: ghost-core-footers-legal-links
name: Legal Links
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22170:286095
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Legal Links

The bottom row of the footer containing legal, compliance, and hygiene links — Privacy Policy, Cookie Policy, Terms & Conditions, Accessibility Statement, etc. Always the very last element in the page layout.

---

## Dimensions

| Property | Value  |
|----------|--------|
| Width    | 2028px |
| Height   | 1540px (canvas — multiple breakpoint variants) |

---

## Colour Tokens

Legal Links use the `HygieneLinks` token set, keyed by breakpoint.

Token path: `C.Color.HygieneLinks.{Breakpoint}.{Property}.{State}`

| Breakpoint | Description             |
|------------|-------------------------|
| `Small`    | Mobile layout           |
| `XL`       | Desktop layout          |

| Property         | Description                               |
|------------------|-------------------------------------------|
| `Label`          | Link text colour                          |
| `Icon`           | Icon fill (if present)                    |
| `Background`     | Item background — transparent by default  |
| `Border`         | Separator/border                          |
| `Indicator`      | Active/hover indicator                    |
| `Icon-Background`| Behind icon — transparent by default      |
| `Icon-Border`    | Around icon — transparent by default      |

---

## States

| State    | Description              |
|----------|--------------------------|
| `Enabled`| Default link state       |
| `Hover`  | Cursor over              |
| `Active` | Being clicked            |

---

## Anatomy

```
© 2025 Club Name  |  Privacy Policy  |  Cookie Policy  |  Terms  |  Accessibility
```

- Horizontal on desktop, stacked on mobile
- Copyright notice always leftmost
- Links separated by `|` or whitespace
- No icons in standard implementation

---

## Content

Content is CMS-driven. Design system defines style only — link labels and URLs are editorial. Required links (legal minimum):
- Privacy Policy
- Cookie Policy / Cookie Settings (interactive — opens cookie consent)
- Terms & Conditions

Optional:
- Accessibility Statement
- Modern Slavery Act
- Competition Rules

---

## Usage Guidelines

- Always present on every page, every breakpoint
- Cookie Settings link must trigger the consent management platform — do not link to a static page
- Never remove — legal requirement
- Copyright year should update automatically — do not hardcode

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-legal-links.md`
2. **Text colour** — update `{S.Color.Text.*}` in Semantic layer; legal links are typically muted/secondary text
3. **Required links** — confirm legal requirements per brand/territory; document any additions here
