---
id: ghost-core-error-pages-404
name: Error Pages — 404
category: error-pages
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22995:384836
figma_page: "- Error pages"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Error Pages — 404

Displayed when a user requests a URL that does not map to any existing page. The purpose is to clearly communicate the content is unavailable and help users recover by guiding them to relevant destinations — homepage, navigation, or search. Full page includes site navigation and footer.

Component name in Figma: `BasePage-Error-404`

---

## Dimensions

| Breakpoint | Width   | Notes                                          |
|------------|---------|------------------------------------------------|
| `X-Large`  | 1440px  | Full-width desktop                             |
| `Small`    | 360px   | Mobile                                         |

---

## Anatomy

```
┌─────────────────────────────────────────────────────────────┐
│  [Background image — full bleed with gradient overlay]      │
│                                                             │
│  [← BACK]                                                   │  ← Back Button
│                                                             │
│  [Crest 80×80]                                              │
│                                                             │
│  {Title}                            ┌────────────────┐     │
│                                     │ 404            │     │  ← Error code box
│  That page cannot be found.         │ ERROR          │     │  (white top border)
│  The link may be broken, or the     └────────────────┘     │
│  page no longer exists. Try heading                         │
│  to our home page, using the menu                           │
│  or one of our useful links.                                │
│                                                             │
│  Useful links                                               │
│  ─────────────────────────────────────────────────────      │
│  Text link →    Text link →    Text link →    Text link →   │
└─────────────────────────────────────────────────────────────┘
```

**Desktop (X-Large):** Error message and code sit side-by-side at the bottom of the content container. Useful links shown in up to 3 columns.
**Mobile (Small):** Error message and code stack vertically. Useful links shown in a single column (up to 4 links).

---

## Anatomy — Key Elements

| Element           | Details                                                             |
|-------------------|---------------------------------------------------------------------|
| Background image  | Full-bleed hero image with black gradient overlay (bottom to top)   |
| Back Button       | `ghost-core-controls-back-button.md` — light background variant     |
| Crest             | 80×80px club crest — from separate brand asset file                 |
| Title             | Dynamic `{Title}` — e.g. "Page not found"                          |
| Body copy         | "That page cannot be found. The link may be broken, or the page no longer exists. Try heading to our home page, using the menu or one of our useful links to find what you're after." |
| Error code box    | 400px wide (XL) / full-width (Small) — white 4px top border; "404 ERROR" in Bold |
| Useful links      | `ghost-core-grids-link-list.md` — white text on dark background; 2–3 columns (XL), 1 column (Small) |

---

## Typography

| Element        | XL                              | Small                           |
|----------------|---------------------------------|---------------------------------|
| Title          | Open Sans Bold, 56px / 68px     | Open Sans Bold, 40px / 56px     |
| Body           | Open Sans Regular, 16px / 24px  | Open Sans Regular, 16px / 24px  |
| Error code     | Open Sans Bold, 36px / 36px     | Open Sans Bold, 32px / 40px     |
| Back button    | Open Sans Bold, 12px / 16px     | Open Sans Bold, 12px / 16px     |
| Useful links   | Open Sans Regular, 14px / 20px  | Open Sans Regular, 14px / 20px  |

---

## Tokens

| Element          | Token                                 |
|------------------|---------------------------------------|
| Page background  | `bg-black` + background image overlay |
| Background image | Full-bleed image with gradient        |
| Gradient overlay | `from-[rgba(0,0,0,0)] to-black`       |
| All text         | `text-white` (inverse — on dark)      |
| Error code border| `border-t-4 border-white`             |
| Back button bg   | `{S.Color.Background.Surface.*}` (light) |

---

## Sub-Components

| Component       | File reference                                  |
|-----------------|-------------------------------------------------|
| Back Button     | `ghost-core-controls-back-button.md`            |
| Crest           | Separate brand asset file (not this Figma file) |
| Useful Links    | `ghost-core-grids-link-list.md`                 |

---

## Behaviour

| Action             | Result                                                   |
|--------------------|----------------------------------------------------------|
| Back Button        | `history.back()` — returns to previous page             |
| Useful link click  | Navigates to the linked destination                      |
| Site header/footer | Present on the 404 page — unlike 500                    |

> **Important:** The full 404 page should include site navigation and footer. The component artboard shows only the content area — assemble with the site header and footer when building the full page.

---

## Accessibility

- `<main>` landmark wraps the error content
- `<h1>` for the page title
- Background image is decorative — `alt=""`
- Back button: `aria-label="Go back"` or visible "BACK" label
- HTTP status code 404 must be served

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-error-pages-404.md`
2. **Background image** — replace with brand-specific imagery (action photography, stadium, etc.)
3. **Crest** — update crest asset reference to the new brand's crest from their separate asset file
4. **Title copy** — `{Title}` is dynamic; default copy can be set at brand level (e.g. "Page not found" vs "Oops!")
5. **Useful links content** — populate with the brand's most important destination links
6. **Error code** — "404 ERROR" format is standard; can adjust text case to suit brand voice
