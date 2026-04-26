---
id: ghost-core-footers-useful-links
name: Useful Links
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22185:1034244
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Useful Links

Columnar link groups within the footer body. Each column has a heading and a list of related links — site sections, services, or external destinations. The main navigational content of the footer.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 2064px |
| Height   | 4180px (multiple column configurations) |

### Component sizes

| Variant           | Width  | Height | Description                     |
|-------------------|--------|--------|---------------------------------|
| Column (master)   | 636px  | 372px  | Single link column with heading |
| Full assembly     | 1832px | 2644px | Multi-column footer link area   |

---

## Structure

Each column contains:
- **Column heading** — section label (e.g. "Club", "Tickets", "Shop")
- **Link list** — 4–8 links using `CategoryLink` component

---

## Colour Tokens

### Column heading
Inherits from Semantic typography tokens — typically `{S.Color.Text.Default.Emphasis}` or equivalent heading colour.

### Links — `C.Color.CategoryLink.{ColourWay}.{Property}.{State}`

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

| Property     | Description          |
|--------------|----------------------|
| `Label`      | Link text colour     |
| `Background` | Link background      |
| `Border`     | Link border          |

### States

| State    | Description              |
|----------|--------------------------|
| `Enabled`| Default link state       |
| `Hover`  | Cursor over              |
| `Active` | Being clicked            |

---

## Anatomy

```
Column heading          Column heading          Column heading
  Link item               Link item               Link item
  Link item               Link item               Link item
  Link item               Link item               Link item
  Link item               Link item
  Link item
```

- 2–4 columns on desktop, stacked on mobile
- Column headings are non-interactive
- Links navigate to internal pages or external URLs

---

## Typical Column Content

| Column          | Example links                                      |
|-----------------|----------------------------------------------------|
| Club            | History, Stadium, Management, Sustainability       |
| Tickets         | Buy Tickets, Season Tickets, Hospitality, Waiting List |
| Shop            | Online Store, Kit, Clearance                       |
| Media           | News, Videos, Podcasts, Photos                     |
| Community       | Foundation, Disability, Schools                    |

> Content is CMS-driven — column structure is configurable per brand/site.

---

## Usage Guidelines

- Maximum 8 links per column — more suggests a structural/IA problem
- Column headings should not be linked — use plain text
- External links should open in a new tab with appropriate `rel` attributes
- On mobile, columns collapse to an accordion pattern (implementation detail — not in this component)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-useful-links.md`
2. **Link colour** — update `CategoryLink` tokens in Semantic layer
3. **Column headings** — update heading text token in Semantic layer
4. **Column count** — typical is 3–4; document brand-specific count and typical content here
5. **Footer background** — if using dark footer, ensure `Inverse` ColourWay is selected
