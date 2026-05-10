---
name: operations-debugging-root-cause
description: Systematic diagnosis of failures using logs, metrics, and traces
---

# Operations Debugging Root Cause

## Purpose
Provide a repeatable process for identifying the root cause of production failures by systematically analyzing telemetry data, reducing MTTR and preventing repeat incidents.

## When to Use
- A production incident or service degradation has been detected
- A test failure has unknown origin and needs structured investigation
- Recurring or intermittent failures that lack an obvious explanation
- Postmortem analysis to identify deeper systemic issues

## When Not to Use
- When the failure cause is already known and a fix is ready
- For simple, one-off errors with clear error messages (just fix them)
- During active data loss or security breach where containment is priority

## Inputs
- Incident description and timestamps
- Application and infrastructure logs
- Metrics dashboards or time-series data
- Distributed trace IDs or correlation IDs
- Recent deployment or configuration change history
- Alert definitions and threshold policies

## Outputs
- Root cause statement with supporting evidence
- Timeline of events leading to failure
- Replication steps or conditions
- Recommended fix and prevention measures
- Updated runbook or monitoring rules

## Rules
- Always start with "what changed" before diving into symptoms
- Do not modify production systems during investigation unless containment is required
- Verify each hypothesis with evidence before moving to the next
- Document every action taken, including dead ends
- Distinguish between trigger cause and systemic cause

## Failure Modes
- Confirmation bias — looking for evidence that supports only one hypothesis
- Stopping at proximate cause instead of tracing to systemic root cause
- Spinning on symptoms without ever isolating the triggering condition
- Ignoring the "happy path" logs that can narrow the window of failure

## Checklist
1. Reproduce the issue or confirm it is still occurring
2. Collect all relevant logs, metrics, and traces for the failure window
3. Identify the last known good state and what changed since then
4. Formulate 2-3 independent hypotheses for the failure
5. Test each hypothesis with targeted log/metric queries
6. Isolate the specific component, code path, or config that failed
7. Determine why the failure was not caught by existing tests or alerts
8. Write the root cause statement and timeline
9. Propose at least one preventive measure per root cause
10. Archive findings in the team's incident documentation
