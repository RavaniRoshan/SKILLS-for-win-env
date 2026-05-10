---
name: deployment-stripe
description: Deploy and configure Stripe integrations
---

# Deployment Stripe

## Purpose
Streamline the deployment, configuration, and testing of Stripe integrations including webhooks, test mode, CLI tooling, and secret management.

## When to Use
- Deploying a new Stripe integration to production
- Configuring Stripe webhook endpoints and event routing
- Managing Stripe API keys and secrets across environments
- Testing payment flows with Stripe test mode or CLI

## When Not to Use
- Designing the payment flow architecture (use a product or architecture decision record)
- Debugging specific Stripe API errors in application code
- General CI/CD pipeline setup (use deployment-ci-cd skill)

## Inputs
- Stripe API keys (publishable and secret) for each environment
- Stripe webhook signing secrets
- Event types that the application needs to handle
- Stripe CLI installation status
- Environment configuration (test mode vs. live mode)

## Outputs
- Configured Stripe webhook endpoints in the Stripe dashboard
- Webhook handler endpoints deployed in the application
- Environment variables for Stripe keys securely stored
- Verified end-to-end payment flow in test mode

## Rules
- Live Stripe keys must never appear in code, logs, or version control; use a secrets manager or CI secrets store
- Webhook endpoints must verify signatures using the signing secret before processing events
- Test mode must be the default for all non-production environments
- Stripe CLI must only be used with test keys unless explicitly authorized
- All webhook events must be idempotent — duplicate events must not cause duplicate charges

## Failure Modes
- Webhook signature verification fails due to clock drift (use tolerance parameter)
- Test mode keys accidentally used in production (add environment assertion checks)
- Webhook endpoint times out because event processing is synchronous (offload to job queue)
- Stripe API version mismatch causes unexpected field formats (pin API version)

## Checklist
- Confirm Stripe secret keys are stored in the secrets manager, not in config files
- Verify webhook endpoints are registered in the Stripe dashboard for the correct environment
- Test webhook signature verification with the Stripe CLI forwarding tool
- Validate idempotency by replaying the same event and checking for duplicate processing
- Run the full payment flow in test mode (checkout → payment → webhook → fulfillment)
- Check that test mode keys are used in staging/development and live keys in production
- Document webhook event types and the corresponding handlers in the codebase
