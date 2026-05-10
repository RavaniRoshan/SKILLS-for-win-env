---
name: product-feature-prioritization
description: Framework-based decision-making for what to build next using RICE, WSJF, and Kano models.
---

# Product Feature Prioritization

## Purpose
Replace opinion-based prioritization with structured, data-informed frameworks to maximize the value delivered per unit of engineering effort.

## When to Use
- Quarterly or sprint planning with more ideas than capacity
- Stakeholders request conflicting features with limited resources
- Building a product roadmap and needing objective sequencing
- Evaluating a backlog after user research or competitive analysis

## When Not to Use
- Emergency fixes or security patches (severity overrides priority)
- Foundational platform work with no direct user-visible value (use cost of delay analysis instead)
- When the team lacks baseline data for any framework—start with qualitative alignment first

## Inputs
- Feature list with descriptions and acceptance criteria
- Engineering effort estimates (story points or t-shirt sizes)
- Business impact data (revenue, retention, acquisition, satisfaction)
- User research or customer request frequency

## Outputs
- Prioritized feature ranking using selected framework(s)
- Rationale document explaining methodology and key trade-offs

## Rules
- At least one quantitative framework (RICE or WSJF) must be applied before any feature is scheduled
- Kano classification must be validated with user research, not assumptions
- Effort estimates must include testing, documentation, and release overhead
- Prioritization must be revisited at least once per quarter as data changes
- Strategic bets (high risk, high reward) may bypass ranking but must be explicitly flagged

## Failure Modes
- Garbage-in-garbage-out: poor data quality invalidates the framework output
- Framework shopping: picking the model that justifies a pre-decided feature
- Analysis paralysis: spending more time prioritizing than building
- Ignoring maintenance and tech debt because they never rank highly in RICE or WSJF

## Checklist
1. Compile the full feature candidate list with brief descriptions
2. Estimate effort for each feature (engineering + testing + release)
3. Apply the chosen framework(s) and compute priority scores
4. Classify each feature using Kano model (basic, performance, delight)
5. Validate Kano classifications with at least 5 user interviews or survey data
6. Produce a ranked list with top 20% of features for the next cycle
7. Flag any strategic overrides and document the rationale
8. Schedule a quarterly re-prioritization review
