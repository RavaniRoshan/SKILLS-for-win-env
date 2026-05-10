---
name: frontend-design-systems
description: Build scalable design systems with tokens, component libraries, and documentation
---

# Frontend Design Systems

## Purpose
Establish a single source of truth for UI components, design tokens, and patterns to enable consistent, scalable, and efficient product development.

## When to Use
- Starting a new product with multiple teams or surfaces
- Consolidating fragmented UI patterns across an existing codebase
- Onboarding new engineers and designers at scale
- Aligning brand identity across web, mobile, and other touchpoints

## When Not to Use
- A single quick prototype or proof of concept
- A codebase with fewer than 3 developers where ad-hoc styling is faster
- When the product is sunsetting or near end of life

## Inputs
- Brand identity guidelines (colors, typography, spacing, iconography)
- Existing component inventory and audit results
- Platform constraints (web, native, responsive breakpoints)
- Stakeholder and consumer team requirements

## Outputs
- Design token specification (JSON/CSS custom properties)
- Component library with documented APIs, states, and variants
- Usage guidelines and code examples
- Versioning and contribution process documentation
- Testing strategy (visual regression, a11y, unit)

## Rules
- All design decisions must be encoded in tokens, not ad-hoc values
- Components must be consumed as a single source of truth — no forking
- Every component must document its states (default, hover, active, disabled, error, loading)
- Breaking changes require a major version bump with migration guide
- Consuming teams must be able to contribute back via a defined process

## Failure Modes
- Token proliferation — too many semantic tokens that overlap or contradict
- Over-engineering — building a design system for a single page application
- Documentation drift — code updates without matching docs
- Rigid components that reject valid use cases, forcing consumers to bypass the system

## Checklist
- [ ] Design tokens cover color, typography, spacing, breakpoints, and shadows
- [ ] Every component has a Storybook/playground entry with all states documented
- [ ] Visual regression tests are configured and passing
- [ ] Accessibility audit passes for all components
- [ ] Versioning strategy is documented and automated (semantic release)
- [ ] Contribution guide exists for adding or modifying components
- [ ] Token changes are reflected across all platforms (web, native, email)
