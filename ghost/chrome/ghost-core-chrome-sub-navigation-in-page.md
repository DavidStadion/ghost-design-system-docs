---
id: ghost-core-chrome-sub-navigation-in-page
name: Sub Navigation — In Page
category: chrome
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22169:236132
figma_page: "- Chrome & Navigation"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Sub Navigation — In Page

A horizontal scrollable navigation bar used for in-page section switching or sub-section filtering, typically placed below the Site Header or below a page hero. Distinct from the main Site Header nav — this is a page-level or section-level control. Contains link items and optional scroll paddles for overflow.

---

## Component Sets

| Component                  | Description                                         |
|----------------------------|-----------------------------------------------------|
| `SubNavigation-Link-Master`| Individual link item master (252 × 64px)            |
| `SubNavigation-Link`       | Link item with full variant matrix                  |
| `SubNavigation-Paddle`     | Scroll paddles for overflow (left/right chevrons)   |
| Full bar assembly          | Complete sub-nav bar with multiple link items       |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## Colour Tokens

### Link Items — `C.Color.SubNavigation.{ColourWay}.{Property}.{State}`

| Property         | Description                                    |
|------------------|------------------------------------------------|
| `Label`          | Link text colour                               |
| `Icon`           | Icon fill                                      |
| `Background`     | Item background                                |
| `Border`         | Active indicator (typically bottom border)     |
| `Icon-Background`| Background behind icon                         |
| `Icon-Border`    | Border around icon                             |

### States

| State      | Description                                       |
|------------|---------------------------------------------------|
| `Enabled`  | Default — link is available                       |
| `Hover`    | Cursor over                                       |
| `Active`   | Currently selected section                        |
| `Disabled` | Link not available in current context             |

---

## Anatomy

```
[‹]  Overview  Squad  Fixtures  Results  Stats  History  [›]
      ═══════
      Active
```

- `[‹]` and `[›]` are `SubNavigation-Paddle` — appear only when content overflows
- Active item has bottom border indicator
- Scrollable horizontally on mobile
- Paddles replace or supplement swipe on certain breakpoints

---

## Sizes

Link items are 252px wide (master) — actual width is content-driven in the assembled bar.

---

## Usage Guidelines

**Use Sub Navigation for:**
- Club / team pages (Overview, Squad, Fixtures, Results, Stats)
- Player profiles (Overview, Stats, Gallery, News)
- Competition pages (Overview, Standings, Results, Schedule)
- Match centre sections (Timeline, Stats, Lineups, Commentary)

**Rules:**
- Always one item in `Active` state
- Items should be short labels (1–2 words)
- If more than 8 items — reconsider information architecture
- Paddles appear automatically when items overflow the container width

**Relationship to other nav components:**
- Site Header nav (Level-1/2/3) — site-wide navigation
- Page Navigation — in-page anchor scrolling
- Sub Navigation — section switching within a specific page type

**Accessibility:**
- `role="navigation"` with `aria-label="Section navigation"`
- `aria-current="page"` on active item
- Paddles: `aria-label="Scroll navigation left/right"`

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-chrome-sub-navigation-in-page.md`
2. **Active indicator colour** — `Border` Active token → typically brand primary; update in Semantic layer
3. **Background** — some brands use a contrasting bar background; update `{S.Color.Background.Surface.*}`
4. **Paddle style** — inherits border radius from `{C.BorderRadius.NavigationPaddle}` → `{S.BorderRadius.Small}` (2px). Override for rounded brands
5. **Sticky offset** — if the sub-nav sticks below a fixed Site Header, document the offset value (accounts for Site Header height) in the brand file
