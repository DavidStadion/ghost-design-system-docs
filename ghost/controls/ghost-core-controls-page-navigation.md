---
id: ghost-core-controls-page-navigation
name: Page Navigation
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22071:16127
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Page Navigation

Section-level navigation items used in sub-navigation bars and in-page anchor navigation. Similar to Tabs but used for scrolling to anchored sections within a single page, rather than switching content panels. Typically displayed as a horizontal scrollable row.

---

## Sizes

| Size    | Width  | Height | Notes                              |
|---------|--------|--------|------------------------------------|
| Small   | 102px  | 40px   | Compact nav bars, mobile           |
| Default | 131px  | 44px   | Standard in-page navigation        |

> Width is content-driven — 102/131px reflects typical label length.

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Colour Tokens

Token path: `C.Color.PageNavigation.{ColourWay}.{Property}.{State}`

| Property         | Description                                    |
|------------------|------------------------------------------------|
| `Label`          | Navigation item text colour                    |
| `Icon`           | Icon fill colour                               |
| `Icon-Background`| Background behind icon                         |
| `Icon-Border`    | Border around icon area                        |
| `Background`     | Item background fill                           |
| `Border`         | Active indicator border (typically bottom)     |

---

## States

| State    | Description                                          |
|----------|------------------------------------------------------|
| `Enabled` | Inactive — section is available                     |
| `Hover`   | Cursor over                                         |
| `Active`  | Currently in-view section — scrollspy driven        |
| `Disabled`| Section not available in current context            |

---

## Anatomy

```
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│  Overview     │ │  Stats        │ │  History      │
│ ═════════════ │ │               │ │               │
└───────────────┘ └───────────────┘ └───────────────┘
    Active             Enabled           Enabled
```

- Horizontal scrollable on mobile when items overflow
- Active state updates as user scrolls (scrollspy behaviour)
- No icon in most implementations — label-only

---

## Usage Guidelines

**Use Page Navigation for:**
- Long-form page sections (player profiles, club pages, article series)
- Sticky navigation that anchors to sections within a page
- Match centre section navigation (Overview, Timeline, Stats, Lineups)

**Difference from Tabs:**
- Tabs switch content panels (one panel visible at a time)
- Page Navigation scrolls to sections (all sections present in the DOM)

**Accessibility:**
- `aria-label="Page sections"` on the nav wrapper
- `aria-current="true"` on the active item (updated via scrollspy)
- Ensure anchor IDs match the `href` values

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-page-navigation.md`
2. **Active indicator** — update `Border` Active token in Semantic layer to brand primary
3. **Border radius** — inherits `{C.BorderRadius.NavigationPaddle}` → `{S.BorderRadius.Small}` (2px)
4. **Sticky behaviour** — document brand-specific sticky offset (e.g. accounts for fixed site header height) in the brand file
