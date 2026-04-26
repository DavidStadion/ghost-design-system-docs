---
id: ghost-core-footers-back-to-top
name: Back to Top
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22190:31043
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Back to Top

A button that scrolls the user back to the top of the page. Always positioned at the bottom-right of the footer, typically inline with Legal Links. Contains an upward arrow icon and optional label.

---

## Component Sets

| Component                    | Description                              |
|------------------------------|------------------------------------------|
| `Footer-BackToTop-Master`    | Single master component (1456 × 208px)   |
| `Footer-BackToTop`           | Full variant matrix (1480 × 654px)       |

---

## Colour Tokens

Token path: `C.Color.BackToTop.{Property}.{State}`

| Property         | Description                                   |
|------------------|-----------------------------------------------|
| `Label`          | Button text colour                            |
| `Icon`           | Arrow icon fill                               |
| `Background`     | Button background                             |
| `Border`         | Button border                                 |
| `Icon-Background`| Background behind arrow icon                  |
| `Icon-Border`    | Border around arrow icon                      |

### States

| State    | Description              |
|----------|--------------------------|
| `Enabled`| Default                  |
| `Hover`  | Cursor over              |
| `Active` | Being pressed            |

---

## Anatomy

```
                                              [ ↑ Back to top ]
```

- Right-aligned within the footer
- Icon: upward chevron or arrow
- Label is optional — icon-only variant acceptable if aria-label is present
- Typically appears inline with Legal Links row

---

## Behaviour

- Smooth scrolls to `top: 0` on click
- Does not appear until user has scrolled past the viewport height (progressive enhancement)
- On very short pages, may be hidden or disabled

---

## Usage Guidelines

- Always rightmost element in the Legal Links row or footer bottom bar
- Use smooth scroll — avoid instant jump
- Label text: "Back to top" — do not abbreviate or change wording arbitrarily
- Not a replacement for sticky navigation — users should be able to access nav without Back to Top

**Accessibility:**
- `aria-label="Back to top"` if icon-only
- Keyboard accessible — focusable and activatable with Enter/Space
- Announced correctly by screen readers when activated

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-back-to-top.md`
2. **Style** — for icon-only round variants (common in rounded-corner brands), update border radius to `{S.BorderRadius.Full}`
3. **Colour** — update token properties in Semantic layer to match new brand
4. **Label** — some brands prefer icon-only; document choice here
