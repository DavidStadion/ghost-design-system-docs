---
id: ghost-core-error-pages-500
name: Error Pages — 500
category: error-pages
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22999:22470
figma_page: "- Error pages"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Error Pages — 500

Used when the server fails to process a valid request due to an internal error. The purpose is to acknowledge the failure, set appropriate expectations, and reassure users that the issue is temporary and not caused by their actions. Unlike the 404 page, the 500 page renders without the site header or footer — the server cannot guarantee those components will load correctly.

Component name in Figma: `BasePage-Error-500`

---

## Dimensions

| Breakpoint | Width   | Height | Notes               |
|------------|---------|--------|---------------------|
| `X-Large`  | 1440px  | 900px  | Full-width desktop  |
| `Small`    | 360px   | 800px  | Mobile              |

---

## Anatomy

```
┌─────────────────────────────────────────────────────────────┐
│  [Background image — full bleed with gradient overlay]      │
│                                                             │
│  [Crest 80×80]                                              │
│                                                             │
│  {Title}                            ┌────────────────┐     │
│                                     │ 500            │     │  ← Error code box
│  It appears there is a problem      │ ERROR          │     │  (white top border)
│  loading the website. Please try    └────────────────┘     │
│  refreshing, or come back and                               │
│  try later.                                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Desktop (X-Large):** Error message and code sit side-by-side. No Back Button. No Useful Links.
**Mobile (Small):** Error message and code stack vertically.

> Key difference from 404: **no Back Button, no Useful Links, no site header or footer**.

---

## Anatomy — Key Elements

| Element           | Details                                                              |
|-------------------|----------------------------------------------------------------------|
| Background image  | Full-bleed hero image with black gradient overlay (bottom to top)    |
| Crest             | 80×80px club crest — from separate brand asset file                  |
| Title             | Dynamic `{Title}` — e.g. "Something went wrong"                     |
| Body copy         | "It appears there is a problem loading the website. Please try refreshing, or come back and try later." |
| Error code box    | 400px wide (XL) / full-width (Small) — white 4px top border; "500 ERROR" in Bold |

**Not present on 500 (unlike 404):** Back Button, Useful Links, site header, site footer.

---

## Typography

| Element    | XL                              | Small                           |
|------------|---------------------------------|---------------------------------|
| Title      | Open Sans Bold, 56px / 68px     | Open Sans Bold, 40px / 56px     |
| Body       | Open Sans Regular, 16px / 24px  | Open Sans Regular, 16px / 24px  |
| Error code | Open Sans Bold, 36px / 36px     | Open Sans Bold, 32px / 40px     |

---

## Tokens

| Element          | Token                                 |
|------------------|---------------------------------------|
| Page background  | `bg-black` + background image overlay |
| Background image | Full-bleed image with gradient        |
| Gradient overlay | `from-[rgba(0,0,0,0)] to-black`       |
| All text         | `text-white` (inverse — on dark)      |
| Error code border| `border-t-4 border-white`             |

---

## Sub-Components

| Component   | File reference                                  |
|-------------|-------------------------------------------------|
| Crest       | Separate brand asset file (not this Figma file) |

---

## Behaviour

| Action       | Result                                                          |
|--------------|-----------------------------------------------------------------|
| Page load    | Full-page render — no header, no footer                         |
| User action  | Implied: manually refresh or navigate away using browser controls |

> **Important:** As this is a server error, there should be no other components on the page such as the site header or footer. The server cannot guarantee those components will load successfully.

---

## Accessibility

- `<main>` landmark wraps the error content
- `<h1>` for the page title
- Background image is decorative — `alt=""`
- HTTP status code 500 must be served
- Do not expose stack traces or technical error details to the user

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-error-pages-500.md`
2. **Background image** — replace with brand-specific imagery; use a different image from the 404 page to avoid confusion
3. **Crest** — update crest reference to the new brand's crest from their separate asset file
4. **Title copy** — `{Title}` default: "Something went wrong"; adjust to brand voice
5. **No header/footer rule** — this is a hard rule, not a design preference; do not override for any brand
6. **Error code display** — some brands prefer to omit "500" from the user-facing UI; document the decision here if suppressed
