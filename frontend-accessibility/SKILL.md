---
name: frontend-accessibility
description: Ensure WCAG compliance, ARIA, keyboard navigation, and screen reader support
---

# Frontend Accessibility

## Purpose
Ensure all users, including those with disabilities, can perceive, understand, navigate, and interact with the application through WCAG-compliant accessible interfaces.

## When to Use
- Designing or implementing new UI components
- Auditing existing pages for accessibility compliance
- Adding interactive elements like modals, dropdowns, or carousels
- Implementing keyboard navigation or screen reader support

## When Not to Use
- Prototypes or internal tools with no public-facing requirements
- When the platform natively handles accessibility (e.g., native mobile components)
- During early ideation before UI patterns are defined

## Inputs
- WCAG 2.2 success criteria level (A, AA, AAA)
- Component or page design specifications
- Target assistive technologies (NVDA, VoiceOver, JAWS)
- User personas including disabled users

## Outputs
- Accessible markup with ARIA attributes where needed
- Keyboard interaction model (tab order, focus trapping, hotkeys)
- Screen reader announcements (live regions, alt text, roles)
- Color contrast ratios meeting AA/AAA thresholds

## Rules
- All interactive elements must be keyboard accessible
- ARIA attributes must be used correctly and only when native HTML semantics are insufficient
- Color is never the sole means of conveying information
- Focus indicators must be visible (minimum 2px offset outline)
- Every non-text element must have a text alternative

## Failure Modes
- Overusing ARIA when native HTML suffices (e.g., <button> instead of <div role="button">)
- Missing focus management in single-page app route transitions
- Ignoring zoom and text resize — layouts that break at 200% zoom
- Auto-playing media without pause controls

## Checklist
- [ ] All interactive elements are reachable and operable via keyboard
- [ ] All images have meaningful alt text or are marked decorative
- [ ] Color contrast meets WCAG AA for text (4.5:1) and non-text (3:1)
- [ ] Focus order follows DOM order and logical reading sequence
- [ ] Custom widgets have proper roles, states, and properties
- [ ] Forms have associated labels and error announcements
- [ ] Dynamic content changes are announced via live regions
- [ ] Page is navigable via skip links and heading hierarchy
