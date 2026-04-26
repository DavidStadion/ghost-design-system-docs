---
id: ghost-core-chrome-sign-in-my-account
name: Sign In & My Account
category: chrome
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22155:192292
figma_page: "- Chrome & Navigation"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Sign In & My Account

The authentication and account access component within the Site Header. Contains two states: unauthenticated (Sign In / SSO link) and authenticated (My Account dropdown trigger with user details). This artboard also documents the My Account dropdown panel itself.

---

## Component Sets

| Component                       | Description                                          |
|---------------------------------|------------------------------------------------------|
| `SSOLink-Master`                | Single SSO sign-in link (unauthenticated, small)     |
| `SSOLink`                       | Full SSO link component with states (164 × 56px)    |
| `MyAccount-DropdownTrigger-Master` | Trigger button when user is signed in (326 × 56px)|
| My Account dropdown panel       | Full dropdown panel with account options             |

---

## States by Authentication

### Unauthenticated

| Component | Size       | Behaviour                             |
|-----------|------------|---------------------------------------|
| SSOLink   | 174 × 56px | Links to sign-in flow / SSO provider  |

### Authenticated

| Component                      | Size       | Behaviour                             |
|--------------------------------|------------|---------------------------------------|
| MyAccount-DropdownTrigger      | 326 × 56px | Opens My Account dropdown panel       |

---

## Colour Tokens

### SSO Link — `C.Color.SSOLink.{Property}.{State}`

| Property    | States                    |
|-------------|---------------------------|
| `Label`     | Enabled, Hover, Active    |
| `Background`| Enabled, Hover, Active    |

### My Account Dropdown Trigger — `C.Color.MyAccount-DropDown-Trigger.{Variant}.{Property}.{State}`

| Variant  | Description                    |
|----------|--------------------------------|
| `Open`   | Dropdown is expanded           |
| `Closed` | Dropdown is collapsed          |

Properties: `Label`, `Icon`, `Background`, `Icon-Background`, `Icon-Border`

---

## Anatomy

### Unauthenticated
```
[ Sign In ]   ← SSOLink
```

### Authenticated
```
[ 👤 David H  ▾ ]   ← MyAccount-DropdownTrigger (Closed)

[ 👤 David H  ▲ ]   ← MyAccount-DropdownTrigger (Open)
┌─────────────────┐
│  My Profile     │
│  Subscriptions  │
│  Settings       │
│  ─────────────  │
│  Sign Out       │
└─────────────────┘
```

---

## Usage Guidelines

- SSO Link should match the sign-in provider branding only if required by contract — otherwise use Ghost standard styling
- My Account trigger always shows the user's name or avatar when authenticated
- Dropdown panel closes on: click outside, Escape key, selecting an option
- Sign Out option always at the bottom, visually separated

**Accessibility:**
- `aria-expanded` on the dropdown trigger
- `aria-haspopup="menu"` on the trigger
- `role="menu"` on the dropdown panel
- `role="menuitem"` on each option
- Keyboard: Enter/Space opens, Escape closes, Arrow keys navigate items

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-chrome-sign-in-my-account.md`
2. **SSO Link** — some brands use a `Common Button` for sign in instead of a text link — document preference here
3. **Avatar** — if brand uses avatar images instead of initials, note size and border radius (inherits from `{C.BorderRadius.Avatar}` → `{S.BorderRadius.Full}`)
4. **Dropdown background** — update `{S.Color.Background.Surface.*}` in Semantic layer
