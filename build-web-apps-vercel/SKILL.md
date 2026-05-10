---
name: build-web-apps-vercel
description: Build applications optimized for Vercel's platform (edge functions, middleware, output)
---

# Build Web Apps Vercel

## Purpose
Defines best practices for architecting, deploying, and operating web applications on Vercel — covering edge functions, middleware configuration, output optimization, and platform-specific features to maximize performance and reliability.

## When to Use
- Deploying a new Next.js, SvelteKit, or static application to Vercel
- Optimizing an existing Vercel deployment for cold starts, edge latency, or build times
- Implementing Vercel middleware for georouting, A/B testing, or authentication
- Configuring output file tracing, ISR, or On-Demand Revalidation for large sites
- Using Vercel Cron Jobs, Edge Config, or KV storage in a project

## When Not to Use
- Application requires a Node.js runtime feature unavailable on Vercel (e.g., native add-ons, long-running WebSocket servers)
- Team needs full control over the underlying infrastructure (custom VPC, bare metal)
- The deployment target is a different platform (Netlify, Cloudflare Pages, self-hosted)

## Inputs
- Project framework and build configuration (next.config.js, svelte.config.js, etc.)
- Expected traffic patterns and geographic distribution of users
- Data storage requirements (Vercel KV, Postgres, Blob, or external provider)
- Environment variables and secrets for staging and production
- Domain and DNS configuration (custom domains, redirects, headers)

## Outputs
- vercel.json configuration file defining routing, headers, redirects, and cron jobs
- Edge Functions and Middleware implementing georouting, auth checks, and A/B testing
- Optimized build output with proper function splitting and file tracing
- Monorepo configuration with relevant framework detection and build settings
- Environment variables and secrets configured per environment in the Vercel dashboard

## Rules
- Middleware must be kept lightweight; use Edge Functions only for short-lived transformations, never for heavy computation or DB queries
- All secrets and API keys must use Vercel Environment Variables, never committed to the repository
- ISR pages must specify a reasonable revalidate window (minimum 30 seconds) to avoid stampedes
- Function memory and timeout must be tuned per endpoint; default 256 MB / 10 s for lightweight, 1 GB / 60 s for compute-heavy
- Configure proper Cache-Control headers on static assets and ISR pages to maximize CDN cache hits

## Failure Modes
- Overloading middleware with expensive imports causing excessive cold starts at every edge region
- Missing fallback for Vercel KV/Edge Config reads – if the store is unavailable, the page should still render from cache
- Not configuring the `functions` key in vercel.json, leaving all endpoints at default memory and timeout
- Monorepo misconfiguration where the framework is auto-detected incorrectly, leading to wrong build command
- Ignoring the 50 MB Edge Function size limit, causing deployments to fail or hit body limits

## Checklist
1. Create or update vercel.json with routes, headers, redirects, and cron job definitions
2. Configure environment variables for all environments in the Vercel dashboard
3. Implement Middleware for georouting, auth checks, or A/B tests (keep imports minimal)
4. Set `functions` key in vercel.json to assign memory/timeout per endpoint pattern
5. Configure ISR with appropriate revalidate windows for semi-dynamic content
6. Set up Vercel Analytics or Speed Insights for performance monitoring
7. Verify build output tracing ensures only necessary files are deployed per function
8. Test cold starts by deploying to a preview branch and measuring initial response times
9. Document deployment process: branch-based previews, production promotion, and rollback steps
