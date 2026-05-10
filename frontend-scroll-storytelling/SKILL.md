---
name: frontend-scroll-storytelling
description: Coordinate scroll position with narrative reveals and scene transitions
---

# Frontend Scroll Storytelling

## Purpose
Create immersive narrative experiences driven by scroll progress, where page content reveals, transforms, and transitions in sync with the user&#39;s scroll position.

## When to Use
- Landing pages with brand storytelling
- Product feature showcases and interactive demos
- Long-form editorial or data journalism pieces
- Tutorials and step-by-step explainers
- Portfolio or case study presentations

## When Not to Use
- Functional applications (dashboards, admin panels, e-commerce)
- Content that users need to scan or search quickly
- Low-power or low-refresh-rate devices without fallback
- Users with prefers-reduced-motion enabled

## Inputs
- Narrative beat map (story points mapped to scroll percentage)
- Scene layout definitions and transition triggers
- Asset and media requirements (images, video, 3D models)
- Performance budget for scroll-driven effects

## Outputs
- Scroll-progress-driven animation timeline
- Scene transition system (enter, stay, exit) tied to scroll positions
- Parallax, reveal, and transform effects keyed to scroll offset
- Progress indicator showing narrative position
- prefers-reduced-motion static alternative

## Rules
- Scroll position must be the single source of truth for all narrative progress
- Each scene must have a dedicated viewport entry and exit trigger
- Performance must never degrade below 50fps — drop effects if needed
- Users must be able to pause/resume auto-scroll or skip scenes
- All content must be accessible linearly without scroll-driven effects

## Failure Modes
- Scroll hijacking that breaks native scroll behavior or momentum
- Visual queasiness from aggressive parallax or perspective transforms
- Content inaccessibility when JavaScript fails or prefers-reduced-motion is set
- Mobile viewport issues (address bar collapsing, overscroll, touch interference)
- Performance drop on low-end devices causing missed scene transitions

## Checklist
- [ ] Narrative beat map documents each scene and its scroll range
- [ ] Each scene has clear entry and exit scroll positions
- [ ] Full narrative works linearly with JavaScript disabled or reduced motion
- [ ] Scroll progress indicator is visible and interactive
- [ ] No scroll hijacking — native scroll behavior is preserved
- [ ] Frame rate stays above 50fps throughout the narrative
- [ ] Mobile viewport and touch scroll behavior are tested
