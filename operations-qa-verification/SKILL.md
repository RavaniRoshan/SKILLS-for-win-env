---
name: operations-qa-verification
description: Define quality assurance processes, test plans, sign-off criteria
---

# Operations QA Verification

## Purpose
Establish a standardized QA process that defines what must be tested, how it is tested, and what constitutes a pass/fail so that releases meet the team's quality bar consistently.

## When to Use
- Before releasing a new feature or bug fix to production
- When onboarding a new service that needs quality gates
- After a production incident to verify the fix and prevent regression
- Establishing CI/CD pipeline quality gates

## When Not to Use
- For throwaway prototypes or experiments (unless they handle real data)
- When the cost of verification exceeds the cost of failure (very rare)
- As a substitute for missing automated tests — do not manual-verify what can be automated

## Inputs
- Feature specification or bug report
- Acceptance criteria defined by product or engineering
- Existing test suite results
- Environment configuration (staging, production-like)
- Risk assessment of the change

## Outputs
- Test plan covering functional, regression, and edge cases
- Executed test results with pass/fail for each case
- Sign-off decision (approved / conditional / rejected)
- List of known defects with severity and workaround
- Updated regression test suite

## Rules
- No sign-off without a passing smoke test on the target environment
- Every test case must have an expected result written before execution
- Blocking defects must be resolved or explicitly waived by an accountable owner
- Tests must be reproducible — document environment state
- Distinguish between test failure and test flakiness explicitly

## Failure Modes
- Testing only the happy path and missing error/edge-case behavior
- Sign-off granted because "it works on my machine" but not in staging
- Test plans written but not executed against the actual build
- Relying solely on manual tests for things that could be automated
- Waiving criteria informally without written acknowledgment

## Checklist
1. Review the acceptance criteria and confirm they are testable
2. Identify all impacted areas (functional, integration, security, performance)
3. Write test cases with preconditions, steps, and expected results
4. Execute tests against the target environment
5. Log defects with reproduction steps and severity
6. Triage defects — identify blockers vs. acceptable issues
7. Obtain sign-off from QA lead and product owner
8. Update the regression test suite with new test cases
9. Archive the test plan and results with the release artifact
10. Retrospect on what escaped to production and improve the test gap
