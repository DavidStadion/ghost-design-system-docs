---
id: ghost-core-controls-reaction-counter
name: Reaction Counter
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22016:756238
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Reaction Counter

A combined icon + numeric counter used to display and trigger reactions on content (e.g. likes, claps). Functions as both a display element and an interactive toggle — pressing it increments the count and switches to an active/selected visual state.

---

## Sizes

| Size    | Width  | Height | Icon       |
|---------|--------|--------|------------|
| Default | 64px   | 32px   | 12 × 12px  |

---

## Colour Ways

| ColourWay | Description                               |
|-----------|-------------------------------------------|
| `Default` | On light/neutral background               |
| `Inverse` | On dark/brand-coloured background         |

---

## States

Reaction Counter has two visual states: **inactive** (not yet reacted) and **active** (user has reacted).

| State    | Description                                         |
|----------|-----------------------------------------------------|
| `Default`| Not reacted — icon unfilled, neutral colour         |
| `Active` | User has reacted — icon filled, brand accent colour |

---

## Anatomy

```
┌──────────────────────────┐
│  [♥ icon 12px]   1,234  │
└──────────────────────────┘
```

- Icon: `Icon-Core/Like` (or equivalent reaction icon)
- Count: numeric, formatted (e.g. 1.2K for large numbers)
- Icon and count are always paired — never shown separately

---

## Usage Guidelines

**Use Reaction Counters on:**
- Articles and news items
- Video content
- Match reports and live blogs

**Behaviour:**
- Tap/click toggles between inactive and active states
- Count updates optimistically in the UI, then confirms via API
- If the user un-reacts, count decrements

**Do not use for:**
- Share counts (use Share Tray)
- Comment counts (use a Text Link to the comments section)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-reaction-counter.md`
2. **Active state colour** — typically brand accent; remap via `{S.Color.Interaction.*}` in Semantic layer
3. **Icon** — reaction type (like, heart, fire) can change per brand/product; document the chosen icon here when forking
