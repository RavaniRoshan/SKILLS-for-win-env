---
name: operations-tradeoff-analysis
description: Explicitly compare costs, benefits, and risks of alternatives
---

# Operations Tradeoff Analysis

## Purpose
Make informed decisions by systematically comparing alternatives across cost, benefit, risk, and opportunity dimensions, providing a defendable rationale for choosing one path over others.

## When to Use
- Choosing between two or more technical solutions (library A vs. library B)
- Deciding whether to build, buy, or partner for a capability
- Selecting a vendor, tool, or platform
- Weighing speed vs. quality vs. scope in a release plan
- Architecting for scalability vs. simplicity vs. time to market

## When Not to Use
- When all options are equivalent — save the effort
- When compliance or security mandates dictate the choice
- For personal preference decisions with no measurable business impact
- When one option is strictly dominated (worse on all dimensions)

## Inputs
- List of alternatives with descriptions
- Evaluation criteria (cost, time, quality, risk, maintainability, etc.)
- Data sources for each criterion (estimates, vendor quotes, benchmarks)
- Stakeholder values and weighting preferences

## Outputs
- Comparison matrix with scores per alternative per criterion
- Weighted ranking of alternatives
- Risk register for each alternative
- Recommended option with supporting rationale
- Sensitivity analysis (how robust is the recommendation to weighting changes?)

## Rules
- Every criterion must be defined before scoring begins
- Scores must be supported by evidence, not gut feel
- Include the "do nothing" option as a baseline
- Document assumptions that could change the outcome
- Present the recommendation and the runner-up with equal clarity

## Failure Modes
- Criteria weighting that is adjusted to justify a pre-chosen option
- Ignoring opportunity cost — "option A costs less" may miss the cost of delays
- False precision — scoring to two decimal places when inputs are guesses
- Comparing apples to oranges by conflating one-time cost with ongoing cost
- Analysis paralysis — spending more on the analysis than the decision is worth

## Checklist
1. Define the decision scope and list all viable alternatives
2. Establish evaluation criteria with stakeholder input
3. Gather data for each alternative against each criterion
4. Score each alternative (e.g., 1-5) per criterion with evidence
5. Apply stakeholder weights to criteria if preferences are known
6. Calculate weighted totals and rank alternatives
7. Identify top risks per alternative and estimate their impact
8. Run a sensitivity check — do small weight changes flip the ranking?
9. Document the recommendation with rationale and runner-up analysis
10. Archive the analysis for future reference and auditability
