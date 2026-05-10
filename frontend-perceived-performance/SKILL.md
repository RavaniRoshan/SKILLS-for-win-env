---
name: frontend-perceived-performance
description: Optimize for user-perceived speed using skeletons, optimistic UI, and lazy loading
---

# Frontend Perceived Performance

## Purpose
Make applications feel faster than they actually are by managing user expectations with skeleton screens, optimistic updates, instant transitions, and progressive loading.

## When to Use
- Page transitions and route changes with network latency
- Data-fetching workflows (list loading, search results, detail views)
- Form submissions and async mutations
- Image-heavy or media-rich pages
- Slow network or high-latency environments

## When Not to Use
- Fully cached or offline-first applications where loading is instant
- When actual performance already meets RAIL targets (<100ms response)
- Simple static pages with no async dependencies

## Inputs
- Loading state specifications for each data dependency
- Network latency measurements (p50, p95, p99)
- Component tree and data-fetching boundaries
- User flow critical path analysis

## Outputs
- Skeleton screen designs matching target layout (not generic spinners)
- Optimistic UI update logic with rollback on failure
- Prefetching and preloading strategies (links, data, assets)
- Lazy loading boundaries for non-critical content
- Transition animations that mask loading time (crossfade, shared element)

## Rules
- Every async operation must show an immediate visual acknowledgement
- Skeleton screens must mirror the final layout shape and size
- Optimistic updates must be rolled back gracefully on error with a clear message
- Images must use progressive loading (blur-up or LQIP) by default
- Route transitions must complete in under 300ms perceived time

## Failure Modes
- Skeleton flash — layout shifts when real content arrives
- False optimism — committing to a change that fails and confusing the user
- Over-prefetching — loading too much data, wasting bandwidth and battery
- Transition jank — animations that drop frames, making perceived speed worse
- No error recovery — optimistic update fails silently without user notification

## Checklist
- [ ] Every loading state has a skeleton that matches the final layout
- [ ] Critical path interactions use optimistic UI with rollback handling
- [ ] Above-the-fold content is prioritized; below-fold is lazy-loaded
- [ ] Images use progressive loading (blur-up, LQIP, or decoding="async")
- [ ] Next likely pages/routes are prefetched after current page loads
- [ ] Route transitions are instant (<300ms) with a placeholder for slow data
- [ ] Error recovery from optimistic updates includes a visible notification
