---
id: ghost-core-chrome-mega-menus
name: Mega Menus
category: chrome
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22160:285021
figma_page: "- Chrome & Navigation"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Mega Menus

Full-width dropdown panels revealed on hover or focus of a Level-1 navigation item. Contain Level-2 primary links and Level-3 supporting links, optionally alongside promotional content (Nav Promo). The largest and most complex navigation component in the system.

---

## Structure

Mega Menus are full-width overlays anchored below the Site Header. Artboard dimensions reflect the full design canvas (3769 × 5469px) — multiple menu configurations are documented side by side.

---

## Navigation Levels

| Level     | Position in Mega Menu                                  |
|-----------|--------------------------------------------------------|
| `Level-2` | Primary column links — bold, prominent                 |
| `Level-3` | Sub-links beneath Level-2 items — smaller, secondary   |

---

## Colour Tokens

Mega Menus share the `C.Color.Navigation.*` token path with the Site Header.

Token path: `C.Color.Navigation.{Breakpoint}.{Level}.{Property}.{State}`

| Property    | Description                                    |
|-------------|------------------------------------------------|
| `Label`     | Link text colour                               |
| `Icon`      | Chevron or arrow icon fill                     |
| `Background`| Link item background                           |
| `Border`    | Link item border / separator                   |
| `Indicator` | Hover/active indicator                         |

### States

| State     | Description                       |
|-----------|-----------------------------------|
| `Enabled` | Default navigable state           |
| `Hover`   | Cursor over a link                |
| `Active`  | Being clicked                     |
| `Selected`| Current sub-section link          |

---

## Anatomy

```
┌─────────────────────────────────────────────────────────────┐
│  Level-2 Link          Level-2 Link          [Nav Promo]   │
│    Level-3 Link          Level-3 Link                      │
│    Level-3 Link          Level-3 Link                      │
│    Level-3 Link                                             │
└─────────────────────────────────────────────────────────────┘
         ↑ Revealed below active Level-1 nav item
```

- Full viewport width, not content-width
- Overlay — sits above page content, does not push layout
- Closes on: click outside, Escape key, focus leaving the panel
- Nav Promo slot is optional (see `ghost-core-chrome-nav-promo.md`)

---

## Usage Guidelines

- Mega Menu is triggered by Level-1 nav items that have children
- Level-1 items with no children navigate directly (no mega menu)
- Maximum recommended Level-2 links per column: 8
- Maximum recommended columns: 4
- Never nest Level-4 links — flatten or simplify instead

**Accessibility:**
- `aria-expanded="true/false"` on the Level-1 trigger
- `aria-haspopup="true"` on Level-1 items with mega menus
- Full keyboard navigation: Tab through links, Escape closes
- Focus trap within the open panel

---

## Related Components

| Component   | File                                  |
|-------------|---------------------------------------|
| Site Header | `ghost-core-chrome-site-header.md`    |
| Nav Promo   | `ghost-core-chrome-nav-promo.md`      |

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-chrome-mega-menus.md`
2. **Panel background** — update `{S.Color.Background.Surface.*}` in Semantic layer; common for new brands to use a tinted or brand-coloured panel
3. **Level-2 vs Level-3 typography** — weight and size differentiation is typography-layer; document brand-specific type scale here when forking
4. **Nav Promo** — optional; note if new brand removes or always includes it
