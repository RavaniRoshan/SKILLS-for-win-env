---
name: thinking-systems-decomposition
description: Separate complex systems into interacting components with well-defined interfaces and responsibilities.
---

# Thinking Systems Decomposition

## Purpose
Make complex systems tractable by dividing them into manageable components with clear boundaries. This enables parallel work, independent testing, and localized reasoning about behavior.

## When to Use
- Understanding a complex system for the first time
- Designing a new system architecture
- Debugging issues that span multiple components
- Refactoring or migrating a monolithic system
- Documenting system architecture for a team

## When Not to Use
- The system is simple enough to understand as a whole
- Decomposition would create artificial boundaries that obscure real interactions
- The system is so tightly coupled that decomposition would require a full redesign first
- The user needs an immediate fix, not a full architectural understanding
- The decomposition would silo work in a way that prevents necessary cross-component understanding

## Inputs
- System description or specification
- Known or suspected components and their responsibilities
- External interfaces and dependencies
- Performance and reliability requirements
- Team structure or organizational boundaries (Conway's Law consideration)

## Outputs
- Component hierarchy or decomposition diagram
- Responsibility and scope definition for each component
- Interface specifications between components
- Dependency graph showing coupling and information flow
- Analysis of cohesion (within components) and coupling (between components)
- Refactoring recommendations if the current decomposition is suboptimal

## Rules
- Each component MUST have a single, well-defined responsibility
- Component boundaries MUST ensure high intra-component cohesion and low inter-component coupling
- Interface specifications between components MUST be explicit and complete
- Circular dependencies between components MUST be eliminated or justified
- The decomposition MUST be hierarchical: each component can itself be decomposed further
- Components MUST be independently testable or replaceable

## Failure Modes
- Over-decomposition: too many tiny components that increase rather than reduce complexity
- Under-decomposition: components that are too large with multiple unrelated responsibilities
- Leaky interfaces: components that expose internal details, creating hidden coupling
- Ignoring Conway's Law: decomposition that fights the organizational structure
- Tight coupling disguised as loose coupling: narrow but semantically coupled interfaces

## Checklist
1. Identify all major functional areas of the system
2. Define the responsibility boundary of each potential component
3. Assess cohesion: are all elements within a component truly related?
4. Assess coupling: what does each component know about others?
5. Define explicit interfaces between components
6. Identify and eliminate circular dependencies
7. Ensure each component can be tested independently
8. Verify decomposition supports required quality attributes
9. Document the decomposition rationale and component responsibilities
10. Review the decomposition with someone unfamiliar with the system
11. Plan for iterative refinement as understanding deepens
