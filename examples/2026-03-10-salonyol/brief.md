# Design Brief: SalonYol — AI-Native Salon Management Platform

## Domain

SalonYol replaces Milano, a 36-year-old legacy salon management system at Salon LYOL, Toronto. It needs to feel like a **luxury salon experience in software** — warm, confident, and effortlessly organized.

## Target Users

| Role | Primary Tasks | Environment |
|------|--------------|-------------|
| **Salon Owner** | KPI dashboard, revenue tracking, staff utilization, reports | Office/tablet, strategic views |
| **Receptionist** | Appointment grid, walk-ins (<30s), client check-in, billing | Front desk, high-speed multi-tasking |
| **Stylist** | My Day view, client history, color formulas, next appointment | Station/tablet, between clients |

## Existing Brand Identity

| Element | Value | Notes |
|---------|-------|-------|
| Primary color | Olive-gold `#997a33` | From Salon LYOL pricing tables |
| Background | Warm cream `#faf8f4` | Not pure white |
| Text | Warm charcoal | Not pure black |
| Dark mode base | Espresso `#1c1917` | Warm, not cold blue-black |
| Heading font | DM Serif Display | Elegant serif for headings |
| Body font | Inter | Clean sans-serif for body |
| Border radius | `0.625rem` | Slightly softer than default |
| Shadows | Warm-toned, low opacity (0.03-0.05) | Subtle depth |

**These are starting points, not constraints.** Competitors may evolve or extend the palette — but must respect the warm, luxury-salon feel. The brand DNA is warmth, not clinical.

## Technical Constraints

- **Stack**: Next.js 15 (App Router) + React 19 + Tailwind CSS 4 + Shadcn/ui + Radix
- **Touch targets**: Minimum 44px (Ontario health regulation for appointment systems)
- **Responsive**: Desktop-first but must work on iPad (receptionist desk)
- **Dark mode**: Required (stylists work in varying lighting)
- **Accessibility**: WCAG AA minimum

## Key Pages to Design For

1. **Appointment Day Grid** — Temporal columns per stylist, 11-state color-coded blocks, drag-and-drop rescheduling, overlap detection
2. **Owner Dashboard** — KPI cards (revenue, appointments, walk-ins, utilization), revenue chart, activity feed, alert banner
3. **Client Profile** — Master-detail: list with VIP badges → detail with color formulas, allergy warnings, visit history
4. **Staff Management** — Staff cards with avatars, schedule management, service assignments
5. **Settings** — 6 tabs: Business Info, Hours & Scheduling, Services, Notifications, Data, Account
6. **Billing** — Receipts, commission tracking, payment processing
7. **Walk-In Flow** — 5 taps, <30 seconds (scan all stylist columns for next available gap)

## Domain-Specific Visual Requirements

### 11 Appointment States (MUST be visually distinct)
```
tentative → booked → confirmed → arrived → in_service → processing → completed → paid
                                                                    cancelled
                                                                    no_show
                                                                    late_cancel
```
Each state needs a distinct, warm-palette color. NO purple (that was a bug).

### VIP Tiers (RFM-weighted badges)
- Platinum (high-value regulars)
- Gold (frequent visitors)
- Silver (moderate engagement)
- Standard (new or infrequent)

### Walk-In Visual Indicator
Walk-in appointments need a distinct visual marker on the grid — they're time-sensitive and the receptionist needs to spot them instantly.

## Anti-Requirements

- **NO purple** — this was a placeholder color that crept into the system
- **NO cold/clinical feel** — this is a luxury salon, not a hospital
- **NO dense data tables** for client-facing views (save density for receptionist power-user mode)
- **NO generic SaaS feel** — no Stripe-clone, no Linear-clone, no identical rounded cards with shadows
- **NO stock illustrations** (Undraw, Humaaans, etc.)

## Mood

Think: **boutique hotel lobby meets high-end appointment book**. The software should feel like the salon itself — warm lighting, natural materials, organized elegance. When a stylist glances at their tablet between clients, the interface should feel calm and clear, not overwhelming.

## Competitors Should Demonstrate

Each concept board must show how their archetype handles:
1. The appointment grid (the most complex view)
2. A KPI dashboard card layout
3. The client profile master-detail pattern
4. The walk-in quick-booking flow concept
5. The 11-state color system for appointments

## Evaluation Criteria (Judge's Rubric)

| Criterion | Weight | What Matters |
|-----------|--------|-------------|
| Accessibility | 25pts | WCAG AA contrast, focus states, touch targets, semantic markup |
| Visual Coherence | 20pts | Consistent application of tokens across all specimens |
| Novelty | 20pts | Does it feel fresh? Or is it every other SaaS dashboard? |
| Implementation Feasibility | 15pts | Can this be built with Tailwind + Shadcn? Are the patterns realistic? |
| Token Completeness | 10pts | Full color ramp, type scale, spacing, motion tokens in JSON |
| Motion & Interaction | 10pts | Purposeful animation spec with reduced-motion alternatives |
