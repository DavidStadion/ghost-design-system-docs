---
id: ghost-core-controls-text-link
name: Text Link
category: controls
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22156:202917
figma_page: "- Controls"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Text Link

An inline hyperlink styled as coloured, underlined text. Used for navigational links within body copy, captions, and lists. Has four states including a `Visited` state — the only control in the system that tracks visit history.

---

## Sizes

Text Links inherit size from surrounding typography — no fixed height token. Width is content-driven.

| Approximate height | Context                  |
|--------------------|--------------------------|
| 24px               | Body copy / default text |

---

## Colour Ways

Text Links support the full ColourSet range plus Default and Inverse.

| ColourWay    | Usage                                      |
|--------------|--------------------------------------------|
| `Default`    | Standard light background                  |
| `Inverse`    | Dark/brand-coloured background             |
| `ColorSet-1` | Accent colour 1 — section-specific use     |
| `ColorSet-2` | Accent colour 2                            |
| `ColorSet-3` | Accent colour 3                            |
| `ColorSet-4` | Accent colour 4                            |
| `ColorSet-5` | Accent colour 5                            |
| `ColorSet-6` | Accent colour 6                            |

---

## States

Text Links have **four states** — distinct from all other controls which use Enabled/Hover/Active/Disabled.

| State      | Description                                              |
|------------|----------------------------------------------------------|
| `Enabled`  | Default unvisited link state                             |
| `Hover`    | Cursor over — typically increases underline weight       |
| `Activated`| Being clicked / keyboard-activated                      |
| `Visited`  | User has previously navigated to this URL                |

> `Visited` state is the only instance in the design system where browser history changes a component's appearance. Ensure the `Visited` token colour is distinct but not jarring.

---

## Anatomy

```
Inline label text with underline
```

- No icon, no container
- Underline is always present (accessibility requirement — do not rely on colour alone)
- Visited state typically shifts to a muted/secondary colour

---

## Usage Guidelines

**Use Text Links for:**
- External URLs (always open in new tab)
- Inline navigation within body copy and rich text
- "Read more", "View all", related content references

**Do not use for:**
- Primary CTAs — use Common Button
- Navigation items — use Tab, Page Navigation, or Back Button
- Trigger actions (open modal, toggle) — use Text Button

**Accessibility:**
- Underline must always be visible — do not remove with CSS
- Distinguish visited links visually from unvisited
- `target="_blank"` links must include `rel="noopener noreferrer"` and notify the user (e.g. via icon or `aria-label`)

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-controls-text-link.md`
2. **ColourSets** — remap `ColorSet-1..6` in Colour-Sets token layer to new brand accent colours
3. **Visited state** — ensure the `Visited` colour has sufficient contrast from `Enabled`; this is a WCAG requirement
4. **Underline** — do not remove in brand variants; it is an accessibility baseline
