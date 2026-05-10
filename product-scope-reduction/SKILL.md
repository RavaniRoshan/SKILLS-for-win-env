---
name: product-scope-reduction
description: Apply MoSCoW, MVP definition, and constraint-based techniques to ship faster without sacrificing quality.
---

# Product Scope Reduction

## Purpose
Systematically trim feature scope to meet deadlines and resource constraints while preserving the core value proposition and user experience quality.

## When to Use
- Approaching a hard deadline with too much work in progress
- Project timeline is at risk and stakeholders resist cutting scope
- Defining an MVP for a new product or experiment
- Quarterly planning with more demand than team capacity

## When Not to Use
- When the true constraint is team productivity or process inefficiency (fix that first)
- Safety-critical features where scope reduction introduces risk
- Contractual obligations with fixed scope agreements

## Inputs
- Full feature list with descriptions and effort estimates
- Project deadline and available team capacity
- Business value and user impact per feature
- Stakeholder priority input

## Outputs
- Reduced scope plan with MoSCoW classification
- MVP definition with explicit "won't have" boundaries
- Phased delivery roadmap for post-launch enhancements

## Rules
- The "Must Have" category must not exceed 50% of total estimated effort
- Every "Must Have" feature must have a clear "what fails without it" justification
- "Won't Have" items must be removed from the schedule, not deferred to the next sprint
- Scope reduction must never compromise security, data privacy, or legal compliance
- Stakeholders must explicitly sign off on the scope reduction proposal

## Failure Modes
- "Must Have" list expands to cover everything, defeating the purpose
- Team over-optimizes for speed and ships a broken or embarrassing experience
- Critical edge cases or error states are cut, leading to production incidents
- Scope is cut but timeline does not change proportionally (inefficiency)
- Stakeholders verbally agree but later add back scope through "small" requests

## Checklist
1. List every planned feature with effort estimate and value score
2. Classify each feature as Must Have, Should Have, Could Have, or Won't Have
3. Verify total effort of Must Have items is ≤ 50% of available capacity
4. For each Must Have feature, document the consequence of its removal
5. Define the MVP boundary: what is NOT included in the initial release
6. Create a phased roadmap for Should Have and Could Have items post-launch
7. Get written stakeholder sign-off on the scope reduction
8. Establish a scope change request process for any additions after sign-off
