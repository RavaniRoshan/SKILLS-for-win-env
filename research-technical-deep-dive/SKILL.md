---
name: research-technical-deep-dive
description: Exhaustive exploration of a technical topic with layered details from overview to implementation.
---

# Research Technical Deep Dive

## Purpose
Develop comprehensive understanding of a technical subject through structured, multi-layered exploration. This enables informed engineering decisions, implementation, and troubleshooting.

## When to Use
- Implementing a system or algorithm based on a paper or specification
- Debugging or optimizing a system that requires deep understanding
- Evaluating whether a technical approach is suitable for a given problem
- Onboarding onto a complex codebase or domain
- Preparing to teach or document a technical subject

## When Not to Use
- A high-level overview is sufficient for the task at hand
- The topic is well-documented with authoritative references that cover the needed depth
- The user needs to make a quick decision, not build deep understanding
- Deep expertise already exists in the team
- The topic is proprietary and detailed information is not accessible

## Inputs
- Topic or system to investigate, with clear scope boundaries
- Primary sources (papers, specifications, official documentation)
- Supplementary sources (blog posts, tutorials, open-source implementations)
- Specific questions or use cases the deep dive should address
- Desired depth layers (overview, conceptual, mathematical, implementation, optimization)

## Outputs
- Layered explanation: executive summary through conceptual, technical, implementation, and optimization levels
- Glossary of key terms and concepts
- Diagrams or pseudocode for algorithms and architectures
- Implementation guide with common pitfalls and best practices
- Curated reference list with annotations on quality and depth

## Rules
- Each layer MUST build on previous layers without assuming knowledge from future layers
- All claims MUST be traceable to authoritative sources or reproducible experiments
- Uncertainty or disagreement in the technical literature MUST be explicitly noted
- Implementation details MUST be distinguished from conceptual understanding
- Performance claims MUST include the context and conditions under which they apply
- Tutorials and blog posts MAY supplement but MUST NOT replace primary sources

## Failure Modes
- Over-reliance on a single source, especially if it is a tutorial rather than a primary source
- Confusing implementation-specific behavior with fundamental properties of the approach
- Ignoring the historical development of an idea, leading to misunderstanding of design rationale
- Presenting outdated information as current without noting the timeline
- Missing critical edge cases because the investigation stopped at the happy path

## Checklist
1. Define the scope and boundaries of the deep dive
2. Collect primary sources (papers, specs, official docs)
3. Collect supplementary sources (tutorials, implementations, discussions)
4. Write an executive summary accessible to a non-expert
5. Develop a conceptual explanation with key intuitions
6. Detail the mathematical or formal specification
7. Describe implementation considerations and design decisions
8. Document optimization techniques and performance characteristics
9. Catalog common pitfalls, edge cases, and failure modes
10. Curate an annotated reference list
11. Identify gaps in your own understanding and sources to fill them
12. Review for accuracy with a domain expert if possible
