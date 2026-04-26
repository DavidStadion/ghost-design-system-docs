---
id: ghost-core-modals-subscription-barrier
name: Subscription Barrier
category: modals
figma_file: SKECCQ8tJwl9QkeVfgiL8Y
figma_node: 22289:426545
figma_page: "- Modals & Pop-Ups"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Subscription Barrier

A modal overlay (paywall/registration wall) that appears when a user attempts to access premium or subscriber-only content. Interrupts the content experience to prompt sign-up or sign-in. One of the highest-stakes conversion touchpoints in the system.

---

## Dimensions

| Breakpoint | Width   | Height | Notes                        |
|------------|---------|--------|------------------------------|
| `X-Large`  | 1440px  | 800px  | Desktop full-viewport modal  |
| `Small`    | —       | —      | Mobile — full screen or sheet|

---

## Sub-Components

| Component | Size       | Description                              |
|-----------|------------|------------------------------------------|
| Crest     | 64 × 64px  | Club crest — brand identity anchor       |
| Title     | 228 × 20px | Primary headline                         |
| Message   | 228 × 24px | Supporting message text                  |

---

## Tokens

Subscription Barrier uses Semantic tokens — no dedicated Component token:

| Element          | Token                               | Usage                             |
|------------------|-------------------------------------|-----------------------------------|
| Modal background | `{S.Color.Background.Surface.*}`    | Modal panel background            |
| Overlay/scrim    | `{S.Color.Overlay.ModalBackground}` | 50% black scrim behind modal      |
| Title text       | `{S.Color.Text.Default.Emphasis}`   | Headline                          |
| Body text        | `{S.Color.Text.Default.Main}`       | Supporting message                |
| CTA buttons      | Via `Common Button` component       | Subscribe / Sign In actions       |

---

## Anatomy

```
┌──────────────────────────────────────────────────────────────┐
│                      [████████████]  ← Scrim (50% black)    │
│                                                              │
│              ┌─────────────────────────────┐                │
│              │  [Crest 64px]               │                │
│              │                             │                │
│              │  Subscribe to read more     │  ← Title       │
│              │  Unlock exclusive content…  │  ← Message     │
│              │                             │                │
│              │  [Subscribe now]            │  ← Primary CTA │
│              │  [Sign in]                  │  ← Secondary   │
│              │                             │                │
│              │  [✕ Close]                  │  ← Dismiss     │
│              └─────────────────────────────┘                │
└──────────────────────────────────────────────────────────────┘
```

---

## Behaviour

| Trigger                    | Action                                     |
|----------------------------|--------------------------------------------|
| User reaches content limit | Barrier appears automatically              |
| User clicks premium item   | Barrier appears immediately                |
| User clicks Subscribe      | Navigate to subscription flow              |
| User clicks Sign In        | Navigate to authentication                 |
| User clicks Close (✕)      | Dismiss barrier (may limit dismissed count)|

---

## Usage Guidelines

- Crest provides trust and brand identity — always include for club-branded products
- Primary CTA must be Subscribe (or equivalent paid action) — never Sign In
- Dismiss option must exist — do not trap the user
- Do not use on more than one piece of content without a reset mechanism
- Content below the barrier is typically blurred or clipped — not hidden entirely

**Accessibility:**
- `role="dialog"` with `aria-modal="true"` and `aria-labelledby`
- Focus trap within modal when open
- Escape key closes the modal
- Return focus to trigger element on close

---

## Theming / Cloning Guide

1. **Duplicate this file** → rename to `{brand}-core-modals-subscription-barrier.md`
2. **Crest** — replace with new brand's crest asset (64px)
3. **Messaging** — update title and body copy to match new brand's tone and subscription product name
4. **CTA** — Common Button styles are inherited from brand button tokens; no separate override needed
5. **Scrim opacity** — `{S.Color.Overlay.ModalBackground}` (50%); some brands increase to 70% for higher urgency feel
