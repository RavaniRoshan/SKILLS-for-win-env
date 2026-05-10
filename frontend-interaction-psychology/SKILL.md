---
name: frontend-interaction-psychology
description: Design interactions that feel immediate, precise, and physically coherent using springs and anticipation
---

# Frontend Interaction Psychology

## Purpose
Create UI interactions that feel natural and physically intuitive by applying principles from psychology and real-world physics — spring animations, hover anticipation, and instant microfeedback.

## When to Use
- Buttons, toggles, sliders, and other direct-manipulation controls
- Drag-and-drop or reorderable lists
- Swipe gestures and pull-to-refresh
- Any interaction where perceived physicality improves usability

## When Not to Use
- Non-interactive decorative elements
- Interactions that must feel purely digital (progress bars, loading spinners)
- When prefers-reduced-motion is active — fall back to instant state changes
- High-latency environments where animation fights perceived speed

## Inputs
- Interaction model specification (tap, swipe, drag, pinch, etc.)
- Physical metaphor choices (spring, friction, snap, magnetic)
- Responsiveness targets (feedback within 50ms, completion within 300ms)
- Platform input characteristics (touch vs. mouse vs. stylus)

## Outputs
- Spring-based animation definitions (tension, friction, mass)
- Anticipation hover states (subtle scale, glow, or position shift before interaction)
- Microfeedback for every gesture (visual, haptic, or auditory)
- Physics parameters that make interactions feel cohesive and consistent

## Rules
- Visual feedback must begin within 50ms of the user action
- All draggable elements must show real-time positional feedback
- Spring animations must use consistent physics parameters across the app
- Hover states must anticipate the action (e.g., button lifts before click)
- Physical metaphors must be internally consistent (don't mix spring + bounce randomly)

## Failure Modes
- Laggy feedback — input accepted but no visual change for >50ms breaks the illusion
- Over-animation — applying physics to everything, causing fatigue
- Inconsistent physics — each component has different spring feel
- Ignoring touch — mouse-only hover effects that don't translate to mobile
- Mismatched metaphor — treating a toggle like a spring but a slider like a snap

## Checklist
- [ ] Every interactive element provides feedback within 50ms
- [ ] Spring parameters are documented and consistent across components
- [ ] Hover states communicate affordance (scale-up, glow, elevation)
- [ ] Touch interactions have equivalent or better feedback than mouse
- [ ] Drag operations show real-time positional tracking
- [ ] A single physics parameter set is used app-wide (exceptions justified)
- [ ] prefers-reduced-motion disables physics animations, uses instant states
