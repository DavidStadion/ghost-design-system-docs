---
id: ghost-core-search-input-field
name: Search — Input Field
category: search
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 23001:6236
figma_page: "- Search"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Search — Input Field

The search text input component. Accepts user query text and triggers a search on submit. Contains a text input field, optional prefix icon (search magnifier), and a clear/submit Icon Button. The entry point for the entire search experience.

---

## Sizes

| Breakpoint | Width  | Height | State         |
|------------|--------|--------|---------------|
| `X-Large`  | 296px  | 52px   | Filled = True |

> Width is fluid — 296px is a reference. Input expands to fill its container.

---

## States

| State      | Description                                         |
|------------|-----------------------------------------------------|
| `Empty`    | Placeholder text visible, no input                  |
| `Filled`   | User has typed — clear (✕) button appears           |
| `Focused`  | Input is active — focus ring visible                |
| `Disabled` | Input not interactive                               |

---

## Sub-Components

| Component      | Size      | Description                        |
|----------------|-----------|------------------------------------|
| `IconButton`   | 36 × 36px | Clear (✕) or Submit (→) button     |

---

## Tokens

Uses `Form.InputField` token set:

| Element        | Token                                    | Usage                  |
|----------------|------------------------------------------|------------------------|
| Input text     | `{S.Color.Text.Default.Main}`            | Typed text             |
| Placeholder    | `{S.Color.Text.Default.Subtle}`          | Placeholder text       |
| Background     | `{S.Color.Background.Default.*}`         | Input fill             |
| Border         | `{S.Color.Border.Default.*}`             | Input border           |
| Focus ring     | `{S.Color.Focus.*}`                      | Focus indicator        |
| Icon           | `{S.Color.Fill.Default.Emphasis}`        | Search magnifier       |

---

## Anatomy

```
┌────────────────────────────────────┐
│  🔍  Search…                  [✕] │  ← Filled state
└────────────────────────────────────┘

┌────────────────────────────────────┐
│  🔍  Search…                      │  ← Empty state (no clear button)
└────────────────────────────────────┘
```

---

## Usage Guidelines

- Autofocus the input when the search page/panel opens
- Show clear (✕) button only when the field has content
- Submit on Enter key and on Submit button press
- Debounce live search suggestions by 300ms minimum
- Placeholder text: "Search" or "Search for players, news, fixtures…"

**Accessibility:**
- `<input type="search">` for native search semantics
- `aria-label="Search"` or `<label>` element
- Clear button: `aria-label="Clear search"`
- Submit button: `aria-label="Submit search"`

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-search-input-field.md`
2. **Border and focus colour** — update `{S.Color.Focus.*}` in Semantic layer to brand primary
3. **Icon colour** — update `{S.Color.Fill.Default.Emphasis}` for new brand
4. **Border radius** — inherits from `{C.BorderRadius.FormField}` → `{S.BorderRadius.Small}` (2px); for rounded brands override to `{S.BorderRadius.Medium}` or `Full`
