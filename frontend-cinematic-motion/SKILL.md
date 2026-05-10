---
name: frontend-cinematic-motion
description: Create film-quality motion with timing, easing, and narrative pacing
---

# Frontend Cinematic Motion

## Purpose
Elevate user interfaces with intentional, film-inspired motion design that guides attention, communicates hierarchy, and supports narrative flow.

## When to Use
- Onboarding sequences, hero animations, or brand storytelling
- Page transitions and route change animations
- Micro-interactions that require emotional impact
- Product reveals, scrolling narratives, or loading choreography

## When Not to Use
- Utility-heavy data dashboards where speed is critical
- Motion-sensitive contexts (users with vestibular disorders) — respect prefers-reduced-motion
- Low-power or low-refresh-rate devices
- Simple state toggles that benefit from instant feedback

## Inputs
- Brand motion guidelines (ease curves, duration ranges, signature moves)
- Narrative beat map (what animates when and why)
- Component tree and layout structure
- Device performance target (frame budget)

## Outputs
- Choreographed animation sequences with staggered timing
- Custom easing curves (cubic-bezier or spring definitions)
- Animation tokens (duration, delay, easing, stagger) for design system
- prefers-reduced-motion fallback strategy

## Rules
- Every animation must have a purpose — never animate for its own sake
- Respect OS-level reduced motion preferences with a static or simplified alternative
- Duration must never exceed 500ms for functional animations (narrative may be longer)
- Orchestration must use stagger delays, not randomized timing
- All motion must use GPU-composited properties (opacity, transform)

## Failure Modes
- Animation-induced motion sickness from parallax or continuous panning
- Layout reflow caused by animating non-composited properties (width, height, top)
- Timing mismatches that make animation feel disjointed or broken
- Forgetting prefers-reduced-motion, causing discomfort for vestibular users

## Checklist
- [ ] Each animation has a documented purpose
- [ ] prefers-reduced-motion media query provides a static alternative
- [ ] All animated properties are GPU-composited (opacity, transform)
- [ ] Easing curves are consistent with brand motion language
- [ ] Stagger delays create clear visual hierarchy, not chaos
- [ ] No animation exceeds 500ms for functional feedback (narrative exceptions reviewed)
- [ ] Frame rate stays above 55fps on target devices
