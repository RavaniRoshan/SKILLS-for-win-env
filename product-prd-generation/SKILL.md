---
name: product-prd-generation
description: Write clear product requirement documents with user stories, acceptance criteria, and edge cases.
---

# Product PRD Generation

## Purpose
Produce structured, unambiguous product requirement documents that align engineering, design, and stakeholders on what to build and why.

## When to Use
- Starting work on a new feature, epic, or product area
- Handing off requirements to an engineering team for sprint planning
- Documenting decisions after discovery research for future reference
- Aligning cross-functional teams (product, design, engineering, QA) on scope

## When Not to Use
- Bug fixes or minor UI tweaks that can be described in a ticket
- Exploration or prototyping phases where requirements are deliberately unknown
- Ongoing maintenance tasks with well-understood expected work

## Inputs
- Problem statement and user research insights
- Business objectives and success metrics
- Technical constraints and platform considerations
- Design mockups or wireframes (if available)

## Outputs
- PRD document with sections: problem, audience, requirements, success metrics, scope, open questions
- User stories with acceptance criteria following Given/When/Then format

## Rules
- The PRD must include a clear "out of scope" section to prevent scope creep
- Every requirement must have a traceable link back to a user need or business objective
- User stories must follow the format: "As a [user], I want [goal] so that [reason]"
- Acceptance criteria must use Given/When/Then format with at least one happy path and one edge case
- Success metrics must be specific, measurable, and have a target value or range

## Failure Modes
- PRD specifies implementation details instead of user outcomes
- Requirements are ambiguous and interpreted differently by engineering and design
- Edge cases and error states are omitted, causing rework during development
- PRD becomes a static document that is not updated as decisions change
- Success metrics are defined but no instrumentation plan exists to measure them

## Checklist
1. Write the problem statement from the user perspective, not the business perspective
2. Define the target user segment and their current workaround
3. Draft user stories for each functional requirement with Given/When/Then criteria
4. Include non-functional requirements (performance, accessibility, security)
5. Document out-of-scope items explicitly
6. Specify success metrics with measurable targets
7. List open questions with owners and decision deadlines
8. Review PRD with engineering, design, and QA before sprint commitment
