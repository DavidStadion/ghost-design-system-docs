---
id: ghost-core-footers-language-picker
name: Language Picker
category: footers
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22170:286590
figma_page: "- Footers"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Language Picker

A control within the footer that allows users to switch the site language. Presented as a trigger button that opens a language selection panel. Only shown on multilingual sites.

---

## Component Sets (from Figma)

| Component              | Size        | Description                              |
|------------------------|-------------|------------------------------------------|
| Trigger (master)       | 652 × 180px | Standalone trigger button                |
| Trigger with variants  | Various     | Full state matrix                        |
| Language panel (small) | 636 × 384px | Dropdown/panel with language options     |
| Language panel (large) | 808 × 620px | Expanded panel, desktop                  |

---

## Colour Tokens

Token path: `C.Color.LanguagePicker-Trigger.{Breakpoint}.{Variant}.{Property}.{State}`

| Breakpoint  | Description     |
|-------------|-----------------|
| `Small`     | Mobile          |
| `X-Large`   | Desktop         |

| Variant  | Description                        |
|----------|------------------------------------|
| `Open`   | Panel is expanded                  |
| `Closed` | Panel is collapsed                 |

---

## Anatomy

### Trigger (Closed)
```
[ 🌐  English  ▾ ]
```

### Trigger (Open) + Panel
```
[ 🌐  English  ▲ ]
┌─────────────────────┐
│  English            │ ← Current language
│  Español            │
│  Français           │
│  Deutsch            │
└─────────────────────┘
```

---

## Usage Guidelines

- Only display if the site has more than one language available
- Current language is pre-selected in the panel
- Selecting a language reloads/redirects to the localised version of the current page where possible
- Globe icon (`🌐`) is the universally understood language selector icon — do not replace

**Accessibility:**
- `aria-expanded` on trigger
- `aria-haspopup="listbox"` on trigger
- `role="listbox"` on the panel
- `aria-selected="true"` on current language
- Language options should show native language names (e.g. "Español" not "Spanish")

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-footers-language-picker.md`
2. **Conditional component** — note here if the brand is single-language (remove entirely) or which languages are supported
3. **Trigger style** — background and border update via `{S.Color.Interaction.*}` in Semantic layer
4. **Panel background** — update `{S.Color.Background.Surface.*}`
