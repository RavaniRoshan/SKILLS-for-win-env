---
name: frontend-information-density
description: Balance clarity and density for expert vs novice users using Miller's law and visual hierarchy
---

# Frontend Information Density

## Purpose
Present the right amount of information for the user's expertise level by balancing data density with clarity, applying visual hierarchy and chunking principles.

## When to Use
- Data dashboards, tables, or analytics interfaces
- Pages with mixed audiences (novice and expert)
- Forms with many fields or complex configuration panels
- Any screen where users report feeling overwhelmed

## When Not to Use
- Minimalist marketing or landing pages
- Single-purpose tools with one primary action
- When user testing confirms density is already optimal

## Inputs
- User research identifying novice vs. expert segments
- Page/content audit with information volume metrics
- Task frequency data (which actions are used most)
- Device and screen real estate constraints

## Outputs
- Tiered layout strategy (default: essential only; expandable: advanced)
- Chunked information groups respecting Miller's Law (7±2)
- Visual hierarchy specification (size, weight, color, spacing)
- Progressive disclosure pattern for secondary data
- Condensed views for expert users (dense tables, keyboard shortcuts)

## Rules
- Default view must serve the novice — never hide essential information
- Expert modes must be opt-in, not default, and clearly discoverable
- Each visual chunk must have a clear heading or label
- Density must never sacrifice hit targets (minimum 44px touch targets)
- Tabular data must support sorting, filtering, and column customization

## Failure Modes
- Novice overload — showing expert-level detail by default
- Expert frustration — hiding frequently used data behind multiple clicks
- False hierarchy — using visual weight inconsistently, misleading users
- Over-chunking — splitting naturally related data into too many separate groups

## Checklist
- [ ] Default view contains only information needed for the primary task
- [ ] Advanced options are available via progressive disclosure
- [ ] Information is grouped into 7±2 chunks per view
- [ ] Visual hierarchy uses size, weight, and spacing consistently
- [ ] Expert mode shortcuts and dense views are available but opt-in
- [ ] Touch targets are minimum 44x44px on interactive elements
- [ ] User testing confirms both novice and expert satisfaction
