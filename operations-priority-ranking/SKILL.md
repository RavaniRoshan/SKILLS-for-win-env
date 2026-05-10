---
name: operations-priority-ranking
description: Determine order of work based on impact, effort, dependencies
---

# Operations Priority Ranking

## Purpose
Establish an objective, repeatable method for ranking competing work items by weighing business impact, implementation effort, urgency, and dependency constraints.

## When to Use
- Backlog of feature requests or bug fixes exceeds available capacity
- Multiple stakeholders are requesting conflicting priorities
- Planning a quarter or sprint and need to decide what goes first
- Triage queue for incoming issues or incidents

## When Not to Use
- When there is only one item to work on (no ranking needed)
- During an active emergency where triage protocols override priority
- When the ranking would be used to deprioritize compliance or security mandates without escalation

## Inputs
- List of all candidate work items with descriptions
- Impact estimates (revenue, users, risk reduction)
- Effort estimates or historical velocity data
- Dependency map between items
- Stakeholder priority signals and deadlines

## Outputs
- Ranked priority list with rationale
- Items explicitly deferred with justification
- "Do now / do next / do later / don't do" buckets
- Escalation note for items needing executive override
- Re-ranking cadence and trigger conditions

## Rules
- Priority must be calculated, not just asserted by the loudest voice
- Include a "don't do" category — not everything needs to be done
- Add explicit deferral reasons so stakeholders know the trade-off
- Re-rank whenever a new item arrives that changes the top 3
- Decouple priority from sequence — high priority may still wait on dependencies

## Failure Modes
- Everything is "P1" — priority inflation destroys the signal
- Ranking by effort alone (easiest first) ignores strategic impact
- Ignoring dependencies so the ranked order creates blocking chains
- No re-ranking mechanism — stale rankings become ignored
- Priority is set without consulting the people doing the work

## Checklist
1. Collect all candidate items in a single list
2. Define ranking criteria (impact, effort, urgency, risk, strategic fit)
3. Score each item against the criteria (low/medium/high or numeric)
4. Sort by score and review for obvious misplacements
5. Identify top-tier items (do now) and bottom-tier items (don't do)
6. Check dependency chains — adjust sequence order within priority tier
7. Add rationale for each item that is explicitly deferred
8. Review the ranked list with stakeholders and adjust as needed
9. Publish the final priority order and expected delivery window per item
10. Set a calendar reminder to re-evaluate priorities within 2 weeks
