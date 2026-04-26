---
id: ghost-core-controls-tabs
name: Tabs
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22051:131284
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Tabs

Horizontal navigation controls that switch between content panels without a page reload. Each tab has a label and optional icon. One tab is always in the Active state — tabs cannot all be inactive simultaneously.

---

## Sizes

| Size    | Height | Icon       | Notes                          |
|---------|--------|------------|--------------------------------|
| Small   | 64px   | 20 × 20px  | Compact navigation bars        |
| Default | 76px   | 24 × 24px  | Standard section navigation    |

> Width is content-driven — label length determines tab width.

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Colour Tokens

Token path: `C.Color.Tab.{ColourWay}.{Property}.{State}`

| Property         | Description                                     |
|------------------|-------------------------------------------------|
| `Label`          | Tab label text colour                           |
| `Icon`           | Icon fill colour                                |
| `Icon-Background`| Background behind icon                          |
| `Icon-Border`    | Border around icon area                         |
| `Background`     | Tab background fill                             |
| `Border`         | Tab border — typically bottom border indicator  |

---

## States

| State      | Description                                          |
|------------|------------------------------------------------------|
| `Enabled`  | Inactive tab — available to select                   |
| `Hover`    | Cursor over an inactive tab                          |
| `Active`   | Currently selected tab — always one per tab group    |
| `Disabled` | Tab is unavailable — content not accessible          |

---

## Anatomy

```
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│  [Icon]  Label │ │  [Icon]  Label │ │  [Icon]  Label │
│ ══════════════ │ │                │ │                │
└────────────────┘ └────────────────┘ └────────────────┘
     Active              Enabled            Enabled
```

- Active indicator is typically a bottom border or background highlight (defined via `Border` token)
- Icon is optional — tabs can be label-only
- Tab row is full-width or content-width depending on layout context

---

## Usage Guidelines

**Use Tabs for:**
- Switching between related content panels (e.g. Squad / Results / Fixtures)
- Section-level navigation within a page
- Profile page sections (Overview / Stats / History)

**Do not use when:**
- There are more than 6 tabs — use a dropdown navigation instead
- The content requires a page reload — use standard navigation links
- Tabs would be confused with the browser's tab bar — rename or reposition

**Accessibility:**
- `role="tablist"` on the container
- `role="tab"` on each tab
- `role="tabpanel"` on each content panel
- `aria-selected="true"` on the active tab
- `aria-controls="{panel-id}"` linking each tab to its panel
- Keyboard: Arrow keys navigate between tabs, Enter/Space activates

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-tabs.md`
2. **Active indicator** — typically brand primary colour on `Border` token; update in Semantic layer
3. **Background** — for pill-style tabs (full background on active), update `Background` Active token
4. **Border radius** — inherits `{C.BorderRadius.NavigationPaddle}` → `{S.BorderRadius.Small}` (2px). For rounded tab styles, override at component level
