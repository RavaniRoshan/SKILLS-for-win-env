---
name: frontend-cognitive-load-reduction
description: Minimize mental effort through progressive disclosure, consistency, and recognition over recall
---

# Frontend Cognitive Load Reduction

## Purpose
Design interfaces that minimize users' mental effort by presenting information progressively, maintaining consistency, and leveraging recognition rather than recall.

## When to Use
- Complex multi-step forms or wizards
- Data-heavy dashboards with many controls
- Onboarding flows for new users
- Any feature where users must make decisions based on information presented

## When Not to Use
- Expert-only tools where speed-of-use trumps learnability
- Single-purpose widgets with trivial interaction (toggle, button)
- When the information density is already minimal

## Inputs
- Task analysis and user journey maps
- Novice vs. expert user personas
- Current information architecture and navigation model
- Error and completion rate data from analytics

## Outputs
- Progressive disclosure strategy (show less, reveal on demand)
- Consistent pattern library (same action, same control)
- Recognition-based navigation (visible options vs. recall commands)
- Split decision-making between system and user (defaults, suggestions)

## Rules
- Never present more than 7 items (Miller's Law) in a single perceptual chunk
- Each step must fit in working memory without requiring recall from prior steps
- Consistent placement — same action must appear in same location every time
- Errors must be prevented (constraints, validation) not just explained
- Visibility of system status must be maintained at all times

## Failure Modes
- Over-chunking — breaking a simple flow into too many steps increases completion time
- Hidden features — progressive disclosure that hides critical functionality
- Inconsistent patterns that force users to re-learn per screen
- No defaults — forcing decisions on every field increases fatigue

## Checklist
- [ ] No single view exceeds 7±2 chunks of information
- [ ] Critical actions are visible without scrolling or expanding
- [ ] All labels and icons are consistent across the application
- [ ] Default values are provided wherever a reasonable assumption exists
- [ ] Errors are prevented with validation constraints rather than post-hoc messages
- [ ] Navigation relies on recognition (visible menus) not recall (commands)
- [ ] Progress indicators show status in multi-step flows
