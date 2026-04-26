---
id: ghost-core-chrome-site-header
name: Site Header
category: chrome
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22160:16241
figma_page: "- Chrome & Navigation"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Site Header

The primary chrome element that wraps every page. Contains the brand logo, main navigation, global utility links (sign in, language picker, search), and optionally a Global Nav bar. Two component sets live within this artboard: `SiteHeader` (standard) and `SiteHeader-Global` (with Global Nav row).

---

## Component Sets

| Component Set     | Height | Description                                              |
|-------------------|--------|----------------------------------------------------------|
| `SiteHeader`      | 670px  | Standard header — logo, nav, utilities                   |
| `SiteHeader-Global`| 954px | Header with additional Global Nav row above main nav     |

---

## Breakpoints

Navigation tokens are breakpoint-keyed, not ColourWay-keyed.

| Breakpoint | Token key | Typical use            |
|------------|-----------|------------------------|
| `Small`    | `Small`   | Mobile — hamburger nav |
| `XL`       | `XL`      | Desktop — full nav bar |

---

## Navigation Levels

The Site Header uses three levels of navigation hierarchy.

| Level     | Description                                          |
|-----------|------------------------------------------------------|
| `Level-1` | Top-level nav items — always visible on desktop      |
| `Level-2` | Mega menu primary links — revealed on Level-1 hover  |
| `Level-3` | Mega menu secondary/supporting links                 |

---

## Colour Tokens

### Navigation items — `C.Color.Navigation.{Breakpoint}.{Level}.{Property}.{State}`

| Property    | Description                                    |
|-------------|------------------------------------------------|
| `Label`     | Nav item text colour                           |
| `Icon`      | Chevron/icon fill                              |
| `Background`| Item background — transparent by default       |
| `Border`    | Item border                                    |
| `Indicator` | Active underline/highlight indicator           |

### States

| State      | Description                                          |
|------------|------------------------------------------------------|
| `Enabled`  | Default — item is navigable                          |
| `Hover`    | Cursor over                                          |
| `Active`   | Being pressed                                        |
| `Selected` | Current section — indicated by `Indicator` token     |

### Global Nav — `C.Color.GlobalNav.{Type}.{Property}.{State}`

| Type               | Description                                    |
|--------------------|------------------------------------------------|
| `GlobalLink`       | Top-bar utility links (e.g. club site, store)  |
| `DropDown-Trigger` | Global nav dropdown trigger button             |

Global Nav properties: `Label`, `Background`, `Indicator`

### Supporting components within Site Header

| Component                     | Token path                                     |
|-------------------------------|------------------------------------------------|
| SSO / Sign In link            | `C.Color.SSOLink.*`                            |
| My Account dropdown trigger   | `C.Color.MyAccount-DropDown-Trigger.*`         |
| Language Picker trigger       | `C.Color.LanguagePicker-Trigger.*`             |
| Hygiene links (utility row)   | `C.Color.HygieneLinks.*`                       |
| More menu (overflow nav)      | `C.Color.MoreMenu.*`                           |

---

## Anatomy

```
┌─────────────────────────────────────────────────────────────┐ ← SiteHeader-Global (optional)
│  [GlobalLink]  [GlobalLink]  [GlobalLink]    [DropDown ▾]  │   Global Nav row
├─────────────────────────────────────────────────────────────┤
│  [Logo]  Nav-1  Nav-2  Nav-3  Nav-4  [Search] [SignIn] [🌐]│ ← SiteHeader
│          ══════                                             │   Selected indicator
└─────────────────────────────────────────────────────────────┘
```

On mobile (`Small`):
```
┌──────────────────────────────┐
│  [Logo]               [☰]   │ ← Hamburger trigger
└──────────────────────────────┘
```

---

## Sub-Components

| Component              | File reference                                         |
|------------------------|--------------------------------------------------------|
| Mega Menus             | `ghost-core-chrome-mega-menus.md`                      |
| Sign In / My Account   | `ghost-core-chrome-sign-in-my-account.md`              |
| Language Picker        | (within this component — trigger only)                 |
| More Menu              | (within this component — overflow nav)                 |
| Search trigger         | Links to `ghost-core-search-input-field.md`            |

---

## Usage Guidelines

- Site Header is always full-width and fixed/sticky to the top of the viewport
- Logo links to the homepage
- On mobile, all Level-1 nav collapses into the hamburger drawer
- `Selected` state on a nav item must reflect the current section — never multiple items selected
- Language Picker only shown if site is multilingual

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-chrome-site-header.md`
2. **Background colour** — the header container background is set at Semantic level, typically `{S.Color.Background.Surface.*}` — update for new brand
3. **Logo** — replace with new brand logo asset; document dimensions and clear space here
4. **Nav levels** — `Level-1` `Indicator.Selected` token drives the active underline colour — key brand differentiator, update in Semantic layer
5. **Global Nav** — not all brands require a Global Nav row; note if removing for a fork
6. **Breakpoints** — `Small` (mobile hamburger) and `XL` (desktop full nav) are the two states; additional breakpoints documented in Layout tokens
