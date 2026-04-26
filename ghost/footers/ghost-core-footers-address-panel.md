---
id: ghost-core-footers-address-panel
name: Address Panel
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22185:1025140
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Address Panel

A footer sub-component displaying the organisation's physical address, contact details, and registered company information. Purely informational — no interactive elements beyond email/phone links.

---

## Dimensions

| Property | Value  |
|----------|--------|
| Width    | 2070px (canvas) |
| Height   | 3523px (multiple variants) |

### Component sizes

| Variant              | Width  | Height | Description                      |
|----------------------|--------|--------|----------------------------------|
| Compact (master)     | 636px  | 192px  | Single column, minimal           |
| Standard (column)    | 296px  | 680px  | Full address with multiple fields |
| Full width assembly  | 1838px | 960px  | Multi-column footer row layout   |

---

## Content Fields

Content is CMS-driven. Typical fields:

| Field              | Format                        | Notes                          |
|--------------------|-------------------------------|--------------------------------|
| Organisation name  | Text                          | Legal registered name          |
| Street address     | Multi-line text               |                                |
| City, postcode     | Text                          |                                |
| Country            | Text                          |                                |
| Phone              | `tel:` link                   | Clickable on mobile            |
| Email              | `mailto:` link                |                                |
| Company number     | Text                          | Registered company number      |
| VAT number         | Text                          | Where applicable               |

---

## Colour Tokens

Address Panel inherits from Semantic text and surface tokens — no dedicated Component token set. Uses:

| Token                         | Usage                           |
|-------------------------------|---------------------------------|
| `{S.Color.Text.Default.Main}` | Primary address text            |
| `{S.Color.Text.Default.Subtle}` | Secondary/meta text (company no., VAT) |
| `{S.Color.Text.Link.*}`       | Email and phone link colours    |

---

## Anatomy

```
Club Name
123 Stadium Road
City, EC1A 1BB
United Kingdom

T: +44 (0)20 1234 5678
E: info@club.com

Registered in England No. 00000000
```

---

## Usage Guidelines

- Required for organisations with legal obligations to display registered details
- Phone and email fields should use proper `tel:` and `mailto:` href values
- Do not use for general contact links — use a dedicated Contact page
- Address content managed via CMS — do not hardcode in templates

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-address-panel.md`
2. **Content** — update with the new brand/club's actual address and registration details
3. **Text colour** — inherits from Semantic text tokens; update if new brand uses a dark footer (ensure contrast)
4. **Conditional** — some brands may not require registered company details; note if removing fields
