---
id: ghost-core-modals-add-to-calendar
name: Add to Calendar
category: modals
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22289:427001
figma_page: "- Modals & Pop-Ups"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Add to Calendar

A multi-step modal allowing users to save a fixture or event to their personal calendar application (Google Calendar, Apple Calendar, Outlook, etc.). Triggered from fixture cards, match pages, and event listings.

---

## Dimensions (canvas)

| Property | Value  |
|----------|--------|
| Width    | 2120px |
| Height   | 4487px (multiple steps and breakpoints) |

### Step sizes

| Step               | Width  | Height | Description                           |
|--------------------|--------|--------|---------------------------------------|
| Step 1 (compact)   | 736px  | 908px  | Calendar provider selection           |
| Step 2 — Google (XL)| 400px | 380px  | Google Calendar confirmation step     |
| Full assembly      | 1888px | 848px  | Wide layout (XL breakpoint)           |

---

## Steps

| Step   | Description                                           |
|--------|-------------------------------------------------------|
| Step 1 | User selects calendar provider (Google, Apple, Outlook, iCal) |
| Step 2 | Provider-specific confirmation or redirect            |

---

## Sub-Components

| Component    | File reference                              |
|--------------|---------------------------------------------|
| Back Button  | `ghost-core-controls-back-button.md`        |
| CTA buttons  | `ghost-core-controls-common-buttons.md`     |

---

## Tokens

Add to Calendar uses Semantic tokens — no dedicated Component token:

| Element          | Token                               | Usage                          |
|------------------|-------------------------------------|--------------------------------|
| Modal background | `{S.Color.Background.Surface.*}`    | Modal panel background         |
| Overlay/scrim    | `{S.Color.Overlay.ModalBackground}` | 50% black scrim                |
| Title text       | `{S.Color.Text.Default.Emphasis}`   | Modal heading                  |
| Body text        | `{S.Color.Text.Default.Main}`       | Instructions / event details   |

---

## Anatomy

### Step 1 — Provider Selection
```
┌─────────────────────────────────────┐
│  Add to your calendar               │  ← Title
│                                     │
│  Man City vs Arsenal                │  ← Event details
│  Sat 15 Mar, 3:00pm                 │
│                                     │
│  [ Google Calendar ]                │  ← Provider options
│  [ Apple Calendar  ]
│  [ Outlook        ]
│  [ Download .ics  ]
│                                     │
│  [✕ Close]                          │
└─────────────────────────────────────┘
```

### Step 2 — Google Calendar
```
┌─────────────────────────────────────┐
│  [← Back]                           │  ← Back Button
│                                     │
│  Opening Google Calendar…           │
│  [Confirm in Google Calendar]       │
└─────────────────────────────────────┘
```

---

## Behaviour

| Action                      | Result                                          |
|-----------------------------|-------------------------------------------------|
| Select Google Calendar      | Opens Google Calendar with pre-filled event     |
| Select Apple Calendar       | Downloads .ics file / opens Calendar app        |
| Select Outlook              | Opens Outlook web or app with event             |
| Download .ics               | Downloads standard calendar file                |
| Back button                 | Returns to Step 1                               |
| Close                       | Dismisses modal                                 |

---

## Accessibility

- `role="dialog"` with `aria-modal="true"` and `aria-labelledby`
- Focus trap within modal
- Escape closes modal, Back button returns to Step 1
- Step transitions should be announced via `aria-live`

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-modals-add-to-calendar.md`
2. **Event details format** — confirm date/time format and whether team crests are shown
3. **Provider list** — confirm which providers to surface for the new brand's primary user base
4. **Visual style** — inherits from surface and text tokens; no additional overrides typically needed
