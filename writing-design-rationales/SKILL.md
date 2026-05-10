---
name: writing-design-rationales
description: Justify design choices with principles, data, and alternatives
---

# Writing Design Rationales

## Purpose
Capture the reasoning behind design decisions so that future contributors understand why a particular approach was chosen, which alternatives were considered, and what trade-offs were accepted.

## When to Use
- A significant architectural or UX decision has been made
- Reviewing a design doc and need to explain choices to stakeholders
- Onboarding new engineers who need context on past decisions
- Auditing why a system works the way it does

## When Not to Use
- For trivial implementation details like variable naming or formatting
- When the decision was purely personal preference with no objective basis
- In place of living documentation — rationales should complement, not replace, docs

## Inputs
- Design problem statement and constraints
- List of candidate solutions considered
- Data or research supporting the chosen approach
- Principles or heuristics applied (e.g., "fail fast", "least surprise")
- Stakeholder feedback received during review

## Outputs
- Decision summary with chosen approach and key alternatives
- Evaluation of each alternative against the design principles
- Trade-off matrix showing what was gained and what was sacrificed
- Assumptions the decision depends on
- Conditions that would trigger revisiting the decision

## Rules
- State the decision and the alternatives considered before giving the rationale
- Each alternative must be evaluated on the same criteria
- Include what was learned or discovered that ruled out other options
- Acknowledge downsides of the chosen approach — no silver bullets
- Link to any data, experiments, or research that informed the decision

## Failure Modes
- Rationalizing the status quo — "we've always done it this way" without evaluation
- Cherry-picking criteria that make the chosen option look best
- Writing only for those who already agree, omitting counterarguments
- Rationale that has no shelf life — no indication of when it might become invalid
- Over-engineering the rationale for a reversible decision that is easy to change

## Checklist
1. State the design decision in one sentence
2. List all alternatives that were seriously considered
3. Define evaluation criteria aligned with design principles
4. Score each alternative against the criteria with supporting evidence
5. Identify the trade-offs accepted with the chosen approach
6. Document key assumptions that could invalidate the decision
7. Note the conditions or time horizon for re-evaluating the decision
8. Include links to supporting data, experiments, or prior discussions
9. Review the rationale with someone who was not involved in the decision
10. Archive the rationale alongside the design document
