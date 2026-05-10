---
name: ai-prompt-systems-design
description: Build reusable, maintainable prompt template systems.
---

# AI Prompt Systems Design

## Purpose
Architect prompt systems that are modular, testable, version-controlled, and easy to maintain across multiple use cases, teams, and model versions.

## When to Use
- Multiple prompts need to share common instructions, formatting, or constraints
- Prompts are maintained by a team and need version control and review
- Same application runs across different models requiring prompt adaptation
- Prompt changes need to be validated before deployment
- Building prompt libraries for reuse across products or features

## When Not to Use
- A single, simple prompt suffices for the entire application
- The prompt is experimental and changes too frequently to formalize
- Only one developer maintains the prompts and no sharing is needed
- The prompt platform lacks template/variable support

## Inputs
- Task descriptions for each prompt in the system
- Shared components (instructions, formatting rules, constraint lists)
- Model-specific requirements and capability differences
- Variable schemas for dynamic content injection
- Testing and validation requirements for each prompt
- Deployment targets and prompt management infrastructure

## Outputs
- Prompt system architecture with component hierarchy and dependency graph
- Reusable prompt components (partials, snippets, macros)
- Variable schemas with types, defaults, and validation rules
- Model adaptation layer mapping base prompts to model-specific versions
- Testing framework for prompt validation
- Versioning and deployment strategy documentation

## Rules
- Every prompt component must have a single responsibility
- Variables must be validated at render time, not at authoring time
- Prompts must never contain hardcoded values that should be variables
- Each prompt must have at least one automated test checking output correctness
- Semver must be applied to prompt system releases with documented changelogs
- Model-specific adaptations must inherit from base templates (never fork)

## Failure Modes
- Template drift: shared components are copied instead of referenced, creating divergence
- Variable explosion: too many configuration knobs make prompts untestable
- Over-abstraction: component hierarchy so deep that the final prompt is opaque
- Model lock-in: prompts written for one model's quirks fail silently on others

## Checklist
1. Inventory all existing prompts and identify common components
2. Design component hierarchy with clear single responsibilities
3. Define variable schemas with validation rules for each prompt
4. Build a model adaptation layer for model-specific variants
5. Implement render-time variable validation
6. Write unit tests for each prompt component and integration tests for full prompts
7. Set up semver versioning and a changelog for the prompt system
8. Document the architecture, component catalog, and contribution guidelines
