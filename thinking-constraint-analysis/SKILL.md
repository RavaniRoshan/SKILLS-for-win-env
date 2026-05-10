---
name: thinking-constraint-analysis
description: Systematically identify hard limits and leverage points within a system to guide problem-solving.
---

# Thinking Constraint Analysis

## Purpose
Map the constraint landscape of a problem to identify where effort is best applied. Some constraints are immutable and must be accepted; others are leverage points where small changes yield large effects.

## When to Use
- A problem seems intractable and the path forward is unclear
- Optimizing a system and need to identify bottlenecks
- Evaluating feasibility of a proposed solution
- Resource allocation decisions under tight budgets
- Negotiation or policy design where understanding constraints is strategic

## When Not to Use
- The system is fully unconstrained (rare in practice)
- The analysis would take longer than trial-and-error problem solving
- All constraints are well-understood and documented
- The user is not willing to act on the findings of the analysis
- The problem is purely creative or generative with no binding constraints

## Inputs
- System or problem description with scope boundaries
- Stated constraints from stakeholders or system specifications
- Domain knowledge to identify implicit or hidden constraints
- Performance or outcome metrics that define success
- Time horizon and resource budgets

## Outputs
- Complete constraint map categorized by type (physical, regulatory, resource, temporal, informational)
- Classification of each constraint as immutable, malleable, or self-imposed
- Bottleneck analysis: which constraints are currently binding?
- Leverage points: constraints that most affect outcomes
- Recommendations for which constraints to accept, challenge, or exploit

## Rules
- Every constraint MUST be explicitly stated — never leave constraints implicit or assumed
- Constraints MUST be categorized by origin (physical, legal, resource, social, self-imposed)
- Each constraint MUST be assessed for mutability — do not assume something is fixed without evidence
- Bottlenecks MUST be identified: the constraint that most limits the desired outcome
- Self-imposed constraints MUST be flagged and their rationale examined
- Constraints that conflict with each other MUST be documented

## Failure Modes
- Treating convention as constraint: assuming something is fixed when it is merely customary
- Missing hidden constraints: failing to identify constraints that are not explicitly stated
- Single-constraint focus: optimizing for one constraint while ignoring others that are equally binding
- Confusing symptoms with constraints: addressing the result of a constraint rather than the constraint itself
- Premature acceptance: giving up on a constraint that could be removed with more effort or creativity

## Checklist
1. List all explicitly stated constraints
2. Identify implicit constraints from domain knowledge
3. Categorize each constraint by type and origin
4. Assess each constraint as immutable, malleable, or self-imposed
5. Identify which constraints are currently binding (active bottlenecks)
6. Analyze interactions and conflicts between constraints
7. Identify high-leverage constraints
8. Distinguish constraints from symptoms
9. Develop strategies for each category of constraint
10. Document the analysis for decision-makers
11. Review and update as constraints change over time
