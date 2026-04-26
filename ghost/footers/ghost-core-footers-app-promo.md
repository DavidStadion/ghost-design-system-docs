---
id: ghost-core-footers-app-promo
name: App Promo
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22190:30700
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# App Promo

A footer sub-component that promotes the club's mobile app with App Store and Google Play download links. Optional — only included if the brand has a published mobile app.

---

## Dimensions

| Property | Value  |
|----------|--------|
| Width    | 1000px (canvas) |
| Height   | 1315px |
| Content  | 752 × 240px |

---

## Structure

Contains:
- Optional heading (e.g. "Download the App")
- App Store badge (Apple)
- Google Play badge (Google)
- Optional app preview image or device mockup

---

## Tokens

App Promo is primarily an asset/content component. Visual tokens used:

| Token                            | Usage                          |
|----------------------------------|--------------------------------|
| `{S.Color.Text.Default.Main}`    | Heading text                   |
| `{S.Color.Background.Surface.*}` | Container background           |

Store badges (App Store, Google Play) are fixed brand assets — their visual appearance is governed by Apple/Google brand guidelines, not Ghost design tokens.

---

## Anatomy

```
Download our app

[ App Store badge ]  [ Google Play badge ]
```

Optional with device image:
```
Download our app          [📱 Device mockup]

[ App Store badge ]
[ Google Play badge ]
```

---

## Usage Guidelines

- Only include if a mobile app exists and is publicly available
- App Store and Google Play badges must conform to each platform's official brand guidelines (size, clear space, colour)
- Do not create custom download buttons — always use official store badges
- Link directly to the app listing, not the app store homepage
- Use UTM parameters on links for tracking

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-app-promo.md`
2. **Conditional** — confirm if the new brand has a mobile app; if not, mark this component as excluded
3. **App store links** — update with the brand's actual App Store and Google Play URLs
4. **Device mockup** — optional; if used, update with the brand's app screenshot
