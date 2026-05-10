---
name: writing-technical-specs
description: Write technical specifications including API contracts, data models, system behavior
---

# Writing Technical Specs

## Purpose
Produce precise, implementation-ready technical specifications that define API contracts, data models, system behavior, and edge cases, enabling unambiguous implementation and testing.

## When to Use
- Designing a new API endpoint, service, or integration
- Adding a feature that changes data models or system behavior
- Defining a protocol or contract between services
- Specifying behavior for complex business logic
- Creating a specification for external partners or third-party integrators

## When Not to Use
- For internal refactoring with no external contract changes
- When the implementation is simpler than writing the spec
- For exploratory code spikes where the requirements are not yet known

## Inputs
- Product requirements or user stories with acceptance criteria
- Existing API contracts and data models
- Business logic rules and constraints
- Performance, security, and compliance requirements
- Integration points with existing systems

## Outputs
- API specification (OpenAPI, GraphQL schema, or equivalent)
- Data model definitions with field types, constraints, and relationships
- State machine or flow diagrams for behavioral logic
- Error scenarios, status codes, and error response formats
- Versioning and migration strategy
- Testing and validation guidelines

## Rules
- Define all request/response fields with types, constraints, and examples
- Enumerate all error states with distinct error codes and messages
- Specify behavior for every edge case, not just the happy path
- Use a machine-readable format (OpenAPI, Protobuf, etc.) as the source of truth
- Include rate limits, pagination, and performance expectations where applicable

## Failure Modes
- Specifying only the happy path and leaving error handling to the implementer's imagination
- Ambiguous field definitions — "string" without format, min/max, or pattern
- Specs that drift from implementation because they are maintained separately
- Over-specifying internal implementation details that should remain encapsulated
- No versioning strategy — making breaking changes without a migration path

## Checklist
1. Define the spec scope and identify all consumers (internal services, external partners, clients)
2. Write the API contract using a machine-readable format (OpenAPI, Protobuf, etc.)
3. Define every field with type, constraints, format, and at least one example
4. Document all error codes, error response shapes, and retry guidance
5. Specify pagination, filtering, sorting, and partial response semantics
6. Describe state transitions for any behavioral logic with a state machine
7. Define data model relationships and referential integrity rules
8. Document authentication, authorization, and rate-limiting requirements
9. Add versioning strategy and migration plan for breaking changes
10. Review the spec with both producers and consumers before implementation begins
