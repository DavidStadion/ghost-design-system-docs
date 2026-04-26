# Ghost Design System

A token-driven design system documented in markdown. Each component lives as a `.md` file — structured, human-readable, and designed to be cloned into new brand design systems.

## How it works

```
ghost/          ← master design system
  controls/
  atoms/
  typography/
  colours/
  ...
arsenal/        ← brand fork (future)
  controls/     ← same structure, different tokens
  ...
```

**Three layers drive everything:**

1. **Figma** — source of truth for visual design (`SKECCQ8tJwl9QkeVfgiL8Y`)
2. **Tokens Studio** — design tokens synced to GitHub (`DavidStadion/ghost-design-system-tokens`)
3. **These `.md` files** — component documentation referencing tokens

## Token hierarchy

```
Primitive  →  raw values (px, hex, rem)
Semantic   →  purpose-mapped aliases (brand.primary, text.inverse)
Colour-Sets → configurable accent palettes (ColourSet-1..6)
Component  →  component-specific tokens (C.Color.CommonButton.*)
```

## Cloning for a new brand

To create a new design system from Ghost:

1. Duplicate the `ghost/` folder → rename it to your brand (e.g. `arsenal/`)
2. In Tokens Studio, duplicate the token sets and update:
   - **Semantic colours** → new brand palette
   - **Border radius** → e.g. `{P.BorderRadius.Full}` for pill buttons
   - **Typography** → new typeface
   - **ColourSet-1..6** → new accent colours
3. Push new tokens to a branch in the token repo
4. The cloned `.md` files inherit automatically via token references — only override what changes

---

## Full Component Inventory — 71 files across 15 categories

> Brand logos, crests, and sponsors are documented here but live in a **separate Figma asset file** (not `SKECCQ8tJwl9QkeVfgiL8Y`). The `figma_file` field in those files is set to `SEPARATE_BRAND_ASSET_FILE` pending the correct file key.

### Styles & Foundations (4)
- [x] `ghost-core-colours.md`
- [x] `ghost-core-effects.md`
- [x] `ghost-core-elevation.md`
- [x] `ghost-core-icons.md`

### Brand (3)
- [x] `ghost-core-brand-logos.md`
- [x] `ghost-core-brand-crest.md`
- [x] `ghost-core-brand-sponsors.md`

### Atoms (7)
- [x] `ghost-core-atoms-advert-placeholders.md`
- [x] `ghost-core-atoms-overlay.md`
- [x] `ghost-core-atoms-images.md`
- [x] `ghost-core-atoms-badges.md`
- [x] `ghost-core-atoms-progress-bars.md`
- [x] `ghost-core-atoms-sponsor-badge.md`
- [x] `ghost-core-atoms-skeleton-animation.md`

### Controls (15)
- [x] `ghost-core-controls-common-buttons.md`
- [x] `ghost-core-controls-icon-buttons.md`
- [x] `ghost-core-controls-text-buttons.md`
- [x] `ghost-core-controls-social-buttons.md`
- [x] `ghost-core-controls-share-tray.md`
- [x] `ghost-core-controls-carousel-paddles.md`
- [x] `ghost-core-controls-reaction-counter.md`
- [x] `ghost-core-controls-action-buttons.md`
- [x] `ghost-core-controls-pagination.md`
- [x] `ghost-core-controls-tabs.md`
- [x] `ghost-core-controls-page-navigation.md`
- [x] `ghost-core-controls-segmented-controller.md`
- [x] `ghost-core-controls-tags.md`
- [x] `ghost-core-controls-back-button.md`
- [x] `ghost-core-controls-text-link.md`

### Dropdowns (2)
- [x] `ghost-core-dropdowns-dropdown.md`
- [x] `ghost-core-dropdowns-filter-dropdown.md`

### Banners (1)
- [x] `ghost-core-banners-banner-ticker.md`

### Tables (3)
- [x] `ghost-core-tables-rte-table-header.md`
- [x] `ghost-core-tables-rte-table-cells.md`
- [x] `ghost-core-tables-rte-table.md`

### Modals & Pop-Ups (2)
- [x] `ghost-core-modals-subscription-barrier.md`
- [x] `ghost-core-modals-add-to-calendar.md`

### Grids and Lists (5)
- [x] `ghost-core-grids-list-card-grid.md`
- [x] `ghost-core-grids-paginated-list.md`
- [x] `ghost-core-grids-list-carousel.md`
- [x] `ghost-core-grids-list-no-results.md`
- [x] `ghost-core-grids-link-list.md`

### Chrome & Navigation (5)
- [x] `ghost-core-chrome-nav-promo.md`
- [x] `ghost-core-chrome-mega-menus.md`
- [x] `ghost-core-chrome-site-header.md`
- [x] `ghost-core-chrome-sign-in-my-account.md`
- [x] `ghost-core-chrome-sub-navigation-in-page.md`

### Footers (10)
- [x] `ghost-core-footers-legal-links.md`
- [x] `ghost-core-footers-language-picker.md`
- [x] `ghost-core-footers-address-panel.md`
- [x] `ghost-core-footers-useful-links.md`
- [x] `ghost-core-footers-social-button.md`
- [x] `ghost-core-footers-app-promo.md`
- [x] `ghost-core-footers-back-to-top.md`
- [x] `ghost-core-footers-sponsors.md`
- [x] `ghost-core-footers-footer.md`
- [x] `ghost-core-footers-brand-element.md`

### Search (9)
- [x] `ghost-core-search-input-field.md`
- [x] `ghost-core-search-news-article-cards.md`
- [x] `ghost-core-search-video-article-cards.md`
- [x] `ghost-core-search-gallery-article-cards.md`
- [x] `ghost-core-search-video-cards.md`
- [x] `ghost-core-search-player-cards.md`
- [x] `ghost-core-search-results-lists.md`
- [x] `ghost-core-search-results-carousel.md`
- [x] `ghost-core-search-base-page.md`

### Error Pages (2)
- [x] `ghost-core-error-pages-404.md`
- [x] `ghost-core-error-pages-500.md`
