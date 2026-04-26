---
id: ghost-core-chrome-nav-promo
name: Nav Promo
category: chrome
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22098:213579
figma_page: "- Chrome & Navigation"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Nav Promo

A promotional content slot that sits within the Mega Menu panel. Used to feature editorial content, upcoming matches, campaigns, or product promotions alongside the navigation links. Non-structural — its presence is optional and content-driven.

---

## Dimensions

| Property | Value  | Notes                                      |
|----------|--------|--------------------------------------------|
| Width    | 1134px | Fixed panel width within mega menu         |
| Height   | 2083px | Canvas height — multiple variants stacked  |

---

## Structure

Nav Promo is a content container, not a token-driven interactive component. Its visual style inherits from:
- Card background and border tokens from the Semantic layer
- Typography tokens for headline and body text
- Image/media tokens for aspect ratio and treatment

---

## Content Variants

Typical content configurations (documented from design — verify current set in Figma):

| Variant         | Content                                           |
|-----------------|---------------------------------------------------|
| Match promo     | Next match fixture with date, time, opponent      |
| Editorial promo | Featured article with image, headline, CTA        |
| Campaign promo  | Brand campaign image with headline and button     |
| Empty / None    | Nav Promo slot removed — nav links fill full width|

---

## Anatomy

```
┌────────────────────────────┐
│  [Image / Media]           │
│  Label / Category tag      │
│  Headline text             │
│  [CTA Button]              │
└────────────────────────────┘
```

---

## Usage Guidelines

- Nav Promo is editorial — content is managed via CMS, not design system
- Should always have a fallback if no promo content is available (collapse slot gracefully)
- CTA within Nav Promo uses `Common Button` or `Text Link` — do not create custom button styles here
- Image must have a defined aspect ratio — do not allow freeform sizing

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-chrome-nav-promo.md`
2. **Background** — update card/surface background in Semantic layer
3. **CTA style** — inherits from the brand's `Common Button` — no separate override needed
4. **Image treatment** — if new brand uses specific image overlays or gradients, document here
5. **Optional slot** — confirm with each brand whether Nav Promo is always present, conditional, or removed entirely
