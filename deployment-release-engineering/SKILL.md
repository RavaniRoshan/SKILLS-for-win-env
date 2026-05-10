---
name: deployment-release-engineering
description: Manage release processes, versioning, changelogs, rollbacks
---

# Deployment Release Engineering

## Purpose
Establish a repeatable, auditable release process that handles versioning, changelog generation, artifact publishing, and rollback procedures.

## When to Use
- Cutting a new release branch or tagging a version
- Generating or updating a changelog for an upcoming release
- Coordinating a hotfix or patch release outside the normal cadence
- Planning a rollback from a faulty release

## When Not to Use
- Daily development and feature work that does not produce a release
- Infrastructure changes that do not involve application versioning
- CI/CD pipeline configuration (use deployment-ci-cd skill)

## Inputs
- Current version number and target version (semver)
- Release branch name or tag convention
- Commit history since last release
- Release notes or changelog content
- Artifact registry credentials and target repository

## Outputs
- Versioned release tag and branch
- Published changelog or release notes
- Deployed release artifacts in the target environment
- Rollback plan and documented procedure

## Rules
- Every release must have a unique, immutable version tag following semver
- Changelog must follow keepachangelog.com format with Unreleased, Added, Changed, Fixed sections
- Hotfixes must branch from the release tag, not from main, and be merged back to both release and main
- Rollback must be fully automated — no manual SQL or file restoration
- No release without a passing CI pipeline on the release commit

## Failure Modes
- Version conflicts when two releases are cut simultaneously (lock the release process)
- Changelog entries are duplicated or missed (enforce changelog enforcement in CI)
- Rollback does not revert database migrations (version all migrations with forward and reverse)

## Checklist
- Verify the release version follows semver and does not duplicate an existing tag
- Confirm changelog includes all relevant changes and is formatted correctly
- Ensure CI pipeline passes on the release commit
- Validate that artifacts are published to the correct registry with the correct tag
- Test the rollback procedure in a staging environment
- Update any version references in documentation or configuration files
- Notify stakeholders of the release and coordinate the deployment window
