---
id: ghost-core-search-player-cards
name: Search — Player Cards
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23052:35684
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Player Cards

A compact card used to surface a player profile result within the search results page. Wider and taller than article row cards to accommodate player portrait imagery and key stats. Used in a dedicated "Players" section of the search results.

---

## Dimensions

| Breakpoint | Width  | Height | Notes                         |
|------------|--------|--------|-------------------------------|
| `X-Large`  | 400px  | 104px  | Default player card (desktop) |

---

## States

| State   | Description                                      |
|---------|--------------------------------------------------|
| Default | Standard resting state                           |
| Hover   | Card-HoverOverlay applied over card surface      |
| Active  | Pressed / tap state                              |

---

## Anatomy

```
┌────────────────────────────────────────────────────────┐
│  [Portrait 80×80]  Player Name              #9         │  ← 104px
│                    Position · Nationality              │
│                    Club Name                           │
└────────────────────────────────────────────────────────┘
```

- **Portrait** — 80×80px player headshot, left-aligned; circular or square with border radius
- **Player name** — prominent, single line
- **Jersey number** — right-aligned or adjacent to name
- **Sub-details** — Position · Nationality · Club, stacked or inline

---

## Tokens

| Element          | Token                              |
|------------------|------------------------------------|
| Player name text | `{S.Color.Text.Default.Emphasis}`  |
| Sub-detail text  | `{S.Color.Text.Default.Subtle}`    |
| Jersey number    | `{S.Color.Text.Default.Main}`      |
| Card background  | `{S.Color.Background.Surface.*}`   |
| Card border      | `{S.Color.Border.Default.*}`       |
| Hover overlay    | `{C.Card.HoverOverlay}`            |

---

## Usage Guidelines

- Always show the player portrait — use a silhouette fallback if image is unavailable
- Jersey number should be visually secondary to the player name
- Clicking the card navigates to the player profile page
- If the player is on multiple teams, show the primary/current club

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-player-cards.md`
2. **Hover overlay** — update `{C.Card.HoverOverlay}` in Component layer
3. **Portrait crop/radius** — circular portraits suit rounded brands; square suits angular brands; update `{C.BorderRadius.Image}` or `{S.BorderRadius.Full}` accordingly
4. **Jersey number accent** — can be tinted to brand primary for high-contrast brands
