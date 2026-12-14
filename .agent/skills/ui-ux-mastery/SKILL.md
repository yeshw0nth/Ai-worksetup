---
name: ui-ux-mastery
description: Enforces the 30 Laws of UX and modern Laws of UI visual craft on all frontend components.
---

# UI & UX ENGINEERING STANDARDS

## PART A: LAWS OF UI (VISUAL CRAFT & ANTI-SLOP)

1. **8pt Spatial Grid:** All margins, paddings, and gaps must follow multiples of 4px / 8px (`p-2`, `p-4`, `p-6`, `gap-4`, `gap-8`). Never use arbitrary pixel values.
2. **60-30-10 Color Hierarchy:**
   - 60% Neutral canvas/background surfaces.
   - 30% Secondary surfaces (cards, sidebars, borders).
   - 10% High-contrast primary accent reserved strictly for primary CTAs and active states.
   - Enforce minimum 4.5:1 WCAG AA text contrast in both Light and Dark modes.
3. **Typography & Scannability:**
   - Maximum 2 font families (1 Sans/Display for UI/headings, 1 Monospace for code/data).
   - Cap body text line length at 60–75 characters (`max-w-prose`) for readability.
   - Use tabular numbers (`tabular-nums`) for pricing, metrics, and dashboards.
4. **Anti-AI-Slop Rules:**
   - Do NOT default to generic purple/indigo gradients or meaningless floating blobs.
   - Compose accessible primitives from `@/components/ui/*` (shadcn/ui + Tailwind). Never write raw custom CSS files unless animating complex keyframes.
5. **Responsive & Mobile-First:** Design for 375px mobile viewports first, scaling cleanly to 768px tablet and 1440px desktop without horizontal overflow.

## PART B: LAWS OF UX (COGNITIVE PSYCHOLOGY)

1. **Cognitive Load & Decisions:**
   - **Hick’s Law & Choice Overload:** Limit primary choices per screen; hide advanced options behind progressive disclosure (accordions/drawers).
   - **Miller’s Law & Chunking:** Group nav items, cards, and form fields into chunks of 5–7 items max.
   - **Tesler’s Law & Pareto Principle:** Surface the vital 20% of features upfront; absorb complexity via smart defaults and autofill.
   - **Occam’s Razor:** Strip decorative clutter that doesn't aid comprehension.
2. **Gestalt Perception & Hierarchy:**
   - **Proximity & Common Region:** Group related elements inside subtle cards or whitespace clusters.
   - **Similarity & Uniform Connectedness:** Identical behaviors must share identical styling; connect multi-step flows visually.
   - **Von Restorff Effect:** Only ONE high-contrast primary CTA per viewport section. Keep destructive actions muted/separated.
   - **Serial Position Effect:** Place top-priority items at the start and end of navbars and lists.
3. **Interaction, Speed & Ergonomics:**
   - **Fitts’s Law:** Minimum 44x44px touch target for interactive buttons/inputs.
   - **Doherty Threshold (<400ms):** Trigger instant visual feedback (<400ms) on every click using optimistic UI, skeleton loaders, or streaming text.
   - **Postel’s Law:** Accept flexible user input formats (auto-trim whitespace, forgiving phone/date parsing) while outputting clean data.
   - **Flow & Paradox of the Active User:** Never rely on manuals or multi-modal onboarding tours—use clear inline microcopy, auto-save, and keyboard shortcuts.
4. **Momentum & Polish:**
   - **Goal-Gradient & Zeigarnik Effect:** Show progress bars with a head start and checklists for incomplete workflows.
   - **Peak-End Rule & Aesthetic-Usability:** Craft polished micro-interactions at task completion and helpful, non-blaming error states.
