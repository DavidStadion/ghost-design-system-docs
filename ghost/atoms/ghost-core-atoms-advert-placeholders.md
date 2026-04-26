---
id: ghost-core-atoms-advert-placeholders
name: Advert Placeholders
category: atoms
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22015:633601
figma_page: "- Atoms"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Advert Placeholders

Design-system representations of standard IAB advertising unit slots. Used in design mockups to reserve space for programmatic or direct-sold advertising. The placeholder is replaced at runtime by the ad-serving platform — the design system only governs the container dimensions and visual treatment.

---

## Ad Unit Sizes (IAB Standard)

| Type              | Width  | Height | IAB Name             |
|-------------------|--------|--------|----------------------|
| `Leaderboard`     | 728px  | 90px   | Leaderboard          |
| `Large Rectangle` | 336px  | 280px  | Large Rectangle      |
| `MPU`             | 300px  | 250px  | Medium Rectangle     |
| `Type4`           | 300px  | 50px   | Mobile Banner        |

---

## Visual Treatment

Advert placeholders use a neutral fill to represent the slot in design — not a token-driven style. In production:

| State       | Visual                                       |
|-------------|----------------------------------------------|
| Loading     | Skeleton animation or neutral background     |
| Filled      | Ad creative (governed by ad platform)        |
| Unfilled    | Collapsed (0 height) or fallback house ad    |

---

## Anatomy

```
┌──────────────────────────────────────────┐
│                                          │
│          [Ad creative / 728×90]          │  ← Leaderboard
│                                          │
└──────────────────────────────────────────┘

┌──────────────┐
│              │
│  [300×250]   │  ← MPU (most common in-article)
│              │
└──────────────┘
```

---

## Placement Guidelines

| Unit          | Typical placement                              |
|---------------|------------------------------------------------|
| Leaderboard   | Top of page below nav, bottom of page          |
| MPU / Large Rect | In-article, sidebar, below content         |
| Mobile Banner | Top of mobile viewport, between content blocks |

**Rules:**
- Ad slots must never overlap navigation, content, or other interactive elements
- Collapsed ad slots (unfilled) must not leave blank whitespace — slots collapse to 0 height
- Label ads clearly with "Advertisement" or "Ad" text above the slot (regulatory requirement in many territories)
- Maintain minimum distance from editorial content per IAB guidelines

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-atoms-advert-placeholders.md`
2. **Slot sizes** — IAB sizes are standard and do not change per brand. Document any brand-specific exclusions (e.g. "this brand does not use Leaderboard on mobile")
3. **Ad label** — confirm wording and position of "Advertisement" label per brand's regulatory obligations
4. **Unfilled behaviour** — document whether unfilled slots show house ads, are hidden, or show a fallback
