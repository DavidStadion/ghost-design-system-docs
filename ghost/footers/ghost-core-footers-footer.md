---
id: ghost-core-footers-footer
name: Footer
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22170:285959
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Footer

The full footer assembly — the complete bottom-of-page chrome element that composes all individual footer sub-components into a single layout. This is the highest-level footer component; all other footer `.md` files document its constituent parts.

---

## Dimensions

| Property | Value  | Notes                                           |
|----------|--------|-------------------------------------------------|
| Width    | 2752px | Full canvas — multiple layout variants          |
| Height   | 7051px | Multiple configurations stacked for reference   |

---

## Composition

The Footer assembles the following sub-components (each documented separately):

| Sub-component     | File                                          | Required |
|-------------------|-----------------------------------------------|----------|
| Brand Element     | `ghost-core-footers-brand-element.md`         | Yes      |
| Useful Links      | `ghost-core-footers-useful-links.md`          | Yes      |
| Legal Links       | `ghost-core-footers-legal-links.md`           | Yes      |
| Social Buttons    | `ghost-core-footers-social-button.md`         | Yes      |
| Language Picker   | `ghost-core-footers-language-picker.md`       | Conditional |
| Address Panel     | `ghost-core-footers-address-panel.md`         | Conditional |
| App Promo         | `ghost-core-footers-app-promo.md`             | Optional |
| Sponsors          | `ghost-core-footers-sponsors.md`              | Conditional |
| Back to Top       | `ghost-core-footers-back-to-top.md`           | Yes      |

---

## Typical Layout (top to bottom)

```
┌────────────────────────────────────────────────┐
│  [Sponsors row]                                │ ← Conditional
├────────────────────────────────────────────────┤
│  [Brand Element]   [Useful Links columns]      │
│                    [Address Panel]             │ ← Conditional
│                    [App Promo]                 │ ← Optional
├────────────────────────────────────────────────┤
│  [Social Buttons]  [Language Picker]           │ ← Language: conditional
├────────────────────────────────────────────────┤
│  [Legal Links]             [Back to Top ↑]     │
└────────────────────────────────────────────────┘
```

---

## Usage Guidelines

- Footer appears on every page — treat as a layout requirement, not an optional element
- Sub-components can be shown/hidden based on site configuration (e.g. no Language Picker for single-language sites)
- Back to Top is always the last item
- Legal Links always at the very bottom
- Footer background is typically distinct from main page background — use `{S.Color.Background.Surface.*}` dark variant

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-footer.md`
2. The Footer itself is a layout container — all visual tokens live in the sub-component files
3. **Background** — footer container background is the main brand-level change; update in Semantic layer
4. **Sub-component inclusion** — document which sub-components are included/excluded for the new brand
5. Each sub-component file must also be duplicated and updated for the new brand
