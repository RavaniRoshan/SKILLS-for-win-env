---
name: operations-task-breakdown
description: Decompose epics into actionable tickets with acceptance criteria
---

# Operations Task Breakdown

## Purpose
Break large, ambiguous epics into small, independently shippable tickets with clear acceptance criteria so that any team member can pick up a ticket and deliver it without additional clarification.

## When to Use
- An epic or user story is too large to fit in a single sprint
- A ticket keeps getting bumped because it is too complex to complete
- Onboarding new contributors who need well-scoped entry points
- Estimating effort for a large initiative

## When Not to Use
- When the epic is already small enough for one person in one sprint
- For research or design spikes where the output is knowledge, not code
- When the team prefers continuous flow without fixed ticket boundaries

## Inputs
- Epic or initiative description with business goals
- Technical design or architecture document
- Known dependencies and integration points
- Team capacity and sprint cadence

## Outputs
- Decomposed ticket list with titles and descriptions
- Acceptance criteria per ticket (given/when/then format)
- Dependency links between tickets
- Estimated effort per ticket
- Definition of done applying to all tickets

## Rules
- Each ticket must be completable in 2-3 days by a single person
- Acceptance criteria must be verifiable (pass/fail, not subjective)
- No ticket may depend on another ticket that is not yet started
- A ticket must add user or system value on its own (not just "refactor X")
- Include a "spike" ticket when the approach is unknown

## Failure Modes
- Tickets that are still too large and get split mid-sprint
- Acceptance criteria that are vague ("works well", "is fast")
- Breaking down by layer (frontend ticket, backend ticket) instead of by feature slice
- Missing integration and testing tickets in the breakdown
- Creating tickets for every tiny subtask — losing sight of the epic goal

## Checklist
1. Restate the epic in one sentence — ensure scope is clear
2. Identify the vertical slices of functionality (end-to-end features)
3. Decompose each slice into tickets that fit the 2-3 day rule
4. Write acceptance criteria for each ticket in given/when/then format
5. Identify dependencies between tickets — reorder to minimize blocking
6. Check that every ticket delivers incremental value independently
7. Estimate each ticket and sum to verify it fits the available capacity
8. Review the breakdown with the team for gaps and overlaps
9. Identify any tickets that need pre-work (spikes, design decisions)
10. Publish the breakdown in the tracking system with epic linkage
