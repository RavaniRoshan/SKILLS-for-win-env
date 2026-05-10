---
name: writing-technical-architecture
description: Describe system structure, components, and interactions for engineers
---

# Writing Technical Architecture

## Purpose
Produce clear, accurate architecture documentation that describes how a system is structured, how its components interact, and the rationale for key design decisions, enabling engineers to understand, maintain, and extend the system.

## When to Use
- Designing a new system or service that needs review and alignment
- Onboarding engineers to an existing complex system
- Conducting an architecture review or RFC process
- Documenting a system after a significant refactor or migration
- Preparing for a security or compliance audit

## When Not to Use
- For simple, single-component systems where code itself is the documentation
- When the architecture is actively changing and documentation would be immediately stale
- As a substitute for runbooks, operational docs, or API specs (complementary, not replacement)

## Inputs
- System requirements and constraints
- Component inventory with responsibilities
- Data flow and integration point descriptions
- Deployment topology and infrastructure details
- Security, scalability, and reliability requirements

## Outputs
- Architecture overview with C4 or similar diagrams (context, containers, components, code)
- Component interaction descriptions with protocols and data formats
- Data model and storage strategy documentation
- Deployment architecture (environments, networking, scaling)
- Security model (auth, encryption, compliance boundaries)
- Key design decisions and trade-offs section

## Rules
- Start with a system context diagram before diving into internals
- Document each component's responsibility, interfaces, and dependencies
- Show data flow for both happy path and error/exceptional paths
- Include deployment and operational concerns, not just code structure
- Keep diagrams simple — one concept per diagram, not everything in one

## Failure Modes
- Architecture diagrams that are out of date on the day they are published
- Documenting structure but not behavior — components listed without interactions
- Hand-waving critical details like authentication, rate limiting, or failure modes
- Architecture that describes what was built but not why — missing design rationale
- Too much detail in one place, overwhelming the reader

## Checklist
1. Identify the audience and scope of the architecture document
2. Draw the system context diagram (system boundaries and external dependencies)
3. Decompose the system into containers/services with clear responsibilities
4. Document each component's API, data stores, and interactions
5. Show data flow diagrams for key user journeys (happy path)
6. Show data flow for failure and edge-case scenarios
7. Document deployment topology and infrastructure dependencies
8. Describe security boundaries, auth flows, and encryption in transit/at rest
9. Capture key design decisions, alternatives considered, and trade-offs
10. Review the document with at least two engineers unfamiliar with the system
