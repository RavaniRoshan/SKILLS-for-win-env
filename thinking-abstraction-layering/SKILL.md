---
name: thinking-abstraction-layering
description: Separate concerns into distinct levels of abstraction to reason about details and big picture independently.
---

# Thinking Abstraction Layering

## Purpose
Manage complexity by isolating reasoning at different levels of abstraction. This prevents details from obscuring strategic thinking and vice versa, enabling clearer analysis at every level.

## When to Use
- Analyzing a complex system with multiple interacting components
- Designing a system architecture or software design
- Debugging a problem that could be at any layer of a stack
- Communicating a technical concept to an audience with varying expertise
- Making decisions that require balancing high-level goals against low-level constraints

## When Not to Use
- The problem is simple enough to hold entirely in working memory
- The layers are so tightly coupled that separation is artificial and misleading
- The user needs immediate action, not analytical decomposition
- Abstraction would obscure critical implementation-specific behavior
- The system is already well-understood at all relevant levels

## Inputs
- System or problem to analyze
- Identification of natural layer boundaries
- Purpose for each layer: what questions should be answered at this level?
- Known interfaces or contracts between layers
- Audience expertise at each layer

## Outputs
- Layer diagram or description with clear boundaries and interfaces
- Analysis at each layer using concepts appropriate to that level
- Traceability map showing how decisions at one layer affect others
- Identification of leaks: details that cross layer boundaries inappropriately
- Recommendations for re-layering if boundaries are poorly chosen

## Rules
- Each layer MUST use concepts and vocabulary appropriate to its level of abstraction
- Layers MUST communicate only through well-defined interfaces — no reaching across layers
- Lower layers MUST NOT know about higher-layer concepts (no upward dependencies)
- Abstraction boundaries MUST be explicit and justified
- If a layer cannot be described without referencing details from another layer, the boundary is wrong

## Failure Modes
- Leaky abstractions: a layer exposes details that should be internal, coupling consumers to implementation
- Wrong granularity: too many layers (analysis paralysis) or too few (everything is a special case)
- Ignoring the mapping between layers: assuming a one-to-one correspondence where it does not exist
- Premature abstraction: creating layers before the requirements at each level are understood
- Rigid layering: refusing to adjust boundaries when new information reveals they are poorly chosen

## Checklist
1. Identify all distinct layers in the system or problem
2. Define the purpose and scope of each layer
3. Specify the interfaces between adjacent layers
4. Verify each layer uses only its own concepts and those of lower layers
5. Check for leaky abstractions
6. Analyze the problem independently at each layer
7. Map cross-layer dependencies and constraints
8. Assess whether the layering is appropriate for the task
9. Document the layering scheme for others
10. Review and adjust layers as understanding deepens
