---
name: deployment-ci-cd
description: Configure continuous integration and delivery pipelines
---

# Deployment CI/CD

## Purpose
Standardize the setup and maintenance of CI/CD pipelines across projects to ensure consistent build, test, and deployment workflows.

## When to Use
- Setting up a new project that requires automated builds and deployments
- Adding or modifying pipeline stages (lint, test, build, deploy)
- Introducing environment promotion strategies (dev → staging → production)
- Configuring secret management and environment variables in CI

## When Not to Use
- One-off manual deployments to a single environment
- Ad-hoc debugging that does not require pipeline changes
- Infrastructure provisioning that is better suited to Terraform or Pulumi

## Inputs
- Source repository URL and branch strategy
- Language/runtime requirements and build tooling
- Target environments and their access credentials
- Test framework and linting configuration
- Deployment artifacts and their destinations

## Outputs
- CI/CD configuration files (e.g., .github/workflows, Jenkinsfile, .gitlab-ci.yml)
- Documented pipeline stages and approval gates
- Verified end-to-end deployment from commit to production

## Rules
- Secrets must never be hardcoded in pipeline configuration files; use the CI provider's secret store
- Pipeline must fail on test failures and lint errors — no force-override
- Every commit to a shared branch must trigger the pipeline; manual triggers only for production deploys
- Rollback step must exist in every production deployment stage

## Failure Modes
- Pipeline passes locally but fails in CI due to environment mismatch (pin tool versions)
- Credentials expire and cause silent deployment failures (set up expiry alerts)
- Parallel job resource contention causes flaky tests (isolate test suites)

## Checklist
- Verify pipeline triggers on push/PR to the correct branches
- Confirm all secrets are injected via environment variables or vault references
- Validate that test and lint stages run before build/deploy stages
- Check that artifact versioning produces unique, traceable identifiers
- Confirm rollback script or workflow exists and is tested
- Ensure pipeline runtime is under the team's acceptable threshold
- Document pipeline stages and approval process in the repository README
