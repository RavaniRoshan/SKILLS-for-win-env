---
name: deployment-supabase
description: Deploy and manage Supabase projects
---

# Deployment Supabase

## Purpose
Provide a repeatable process for deploying, configuring, and maintaining Supabase projects including branching, database backups, edge functions, and row-level security.

## When to Use
- Creating a new Supabase project for development, staging, or production
- Managing Supabase database branching for PR preview environments
- Deploying or updating Supabase Edge Functions
- Configuring database backups, point-in-time recovery, or migration workflows
- Applying Row-Level Security policies and schema migrations

## When Not to Use
- General PostgreSQL administration or query optimization
- Setting up CI/CD pipelines (use deployment-ci-cd skill)
- Frontend or client-side integration with Supabase

## Inputs
- Supabase project reference ID and access token
- Database migration SQL files (in order)
- Edge Function source code and configuration
- Branch name and target environment mapping
- Backup schedule and retention policy
- RLS policy definitions

## Outputs
- Supabase project configured with the correct auth settings, API keys, and add-ons
- Database migrations applied in order with no drift
- Edge Functions deployed and accessible via the correct routes
- Automated backup schedule and point-in-time recovery configured
- Branching workflow connected to the repository for preview deployments

## Rules
- All schema changes must be applied via migration files, never through the Supabase Dashboard SQL editor
- Edge Functions must be stateless — they should not rely on local filesystem or in-memory cache
- RLS policies must be enabled on all user-facing tables and tested before deployment
- Database branching must not be used for production data; production data must never sync to preview branches
- Supabase service_role key must only be used in server-side or Edge Function contexts

## Failure Modes
- Migration order gets out of sync between environments (use a migration management tool like Supabase CLI)
- Edge Function timeout due to cold start or insufficient compute (increase timeout or allocate more resources)
- RLS policy is too permissive and exposes data (apply principle of least privilege)
- Backup retention is too short to recover from a weekend incident (set retention to at least 30 days)

## Checklist
- Verify Supabase CLI is authenticated with the correct access token
- Confirm all migrations apply cleanly in order with `supabase db push --dry-run`
- Test Edge Functions locally with `supabase functions serve` before deploying
- Validate RLS policies with the SQL editor using the anon key
- Check that backups are enabled and point-in-time recovery is configured
- Enable branching and link the repository with `supabase link`
- Document the project reference ID, URL, and anon key locations for the team
