---
name: build-web-apps-nextjs
description: Best practices for Next.js development (app router, Server Components, caching)
---

# Build Web Apps NextJS

## Purpose
Defines canonical patterns for building Next.js applications using the App Router, React Server Components, streaming, and the built-in caching layer to maximize performance, developer experience, and deployment simplicity.

## When to Use
- Starting a new Next.js project with the App Router (>= Next.js 13.4)
- Migrating existing pages from the Pages Router to the App Router
- Deciding between Server Components, Client Components, or shared code for a feature
- Configuring revalidation strategies for ISR, static rendering, or dynamic data
- Setting up route groups, parallel routes, or intercepting routes

## When Not to Use
- Application requires a different framework (e.g., Remix, SvelteKit, or a pure SPA with Vite)
- Team is not yet familiar with React Server Components and async component patterns
- Most pages require real-time state synchronization with minimal latency

## Inputs
- Route structure derived from the application's information architecture
- Data requirements per route (static, dynamic, or revalidating)
- Authentication and authorization constraints (middleware, protected layouts)
- Performance budgets (LCP, TTI, bundle size limits per route)

## Outputs
- Next.js project using the App Router with proper file conventions
- Server Components used by default; Client Components extracted to leaf-level leaves
- Data fetching implemented with fetch-based caching, server actions, or ORM queries
- Route segments with appropriate dynamic, static, or ISR rendering strategies
- Middleware for auth redirects, internationalization, or bot detection

## Rules
- Every component must be a Server Component by default; add `"use client"` only when using hooks, event handlers, or browser-only APIs
- Data fetching in Server Components must be colocated in the page or layout file; avoid separate data‑fetching hooks
- Use the `next/font` module for font loading to eliminate layout shift
- Never import server-only code (database clients, tokens, secrets) into Client Components
- All route handlers and server actions must validate input with a schema library (zod, valibot)

## Failure Modes
- Putting `"use client"` on a parent component, forcing all children to be serialized to the client
- Over-using `revalidate = 0` when a stale-while-revalidate approach would suffice
- Missing `generateStaticParams` for dynamic routes that could be pre-rendered
- Large client bundles caused by importing heavy libraries into Client Components
- Accidentally exposing sensitive data by passing full DB objects from Server to Client Components

## Checklist
1. Create the route structure using App Router conventions (layout.tsx, page.tsx, loading.tsx)
2. Identify each route's rendering strategy: static, dynamic, ISR, or fully dynamic
3. Write data-fetching logic in Server Components using fetch (with revalidation) or a DB client
4. Extract interactive elements into leaf Client Components with minimal props
5. Add loading.tsx and error.tsx boundaries for each route segment
6. Configure middleware for auth, redirects, or locale detection
7. Set up route groups for shared layouts without URL nesting
8. Verify bundle size per route using `next build --debug` or `@next/bundle-analyzer`
9. Test ISR pages by publishing content and confirming revalidation within the expected window
