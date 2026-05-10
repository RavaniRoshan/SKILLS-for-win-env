---
name: frontend-rendering-performance
description: GPU-accelerated animations, layout thrashing avoidance, and frame budget management
---

# Frontend Rendering Performance

## Purpose
Achieve smooth 60fps (or 120fps) rendering by optimizing the browser rendering pipeline, avoiding layout thrashing, using GPU compositing, and respecting the frame budget.

## When to Use
- Animations, transitions, or any visual change that runs at 60fps
- DOM-heavy applications with frequent repaints (dashboards, feeds, tables)
- Canvas, WebGL, or WebGPU rendering contexts
- Scroll-driven effects, parallax, or infinite scroll
- Any page where jank or dropped frames have been reported

## When Not to Use
- Static pages with no dynamic visual changes
- Server-rendered content with minimal client interactivity
- Initial build phase before performance profiling is possible

## Inputs
- Performance profile data (Chrome DevTools Performance tab, Lighthouse)
- Frame budget target (16.7ms for 60fps, 8.3ms for 120fps)
- Animation and interaction specifications
- Target device specifications (CPU, GPU, RAM)

## Outputs
- GPU-composited animation implementation (transform, opacity only)
- Layout thrashing elimination strategy (batch reads, avoid forced reflow)
- Frame budget allocation per frame (script, style, layout, paint, composite)
- Will-change and containment strategy for paint areas
- Virtual scrolling for long lists (windowed rendering)

## Rules
- Never animate layout-triggering properties (width, height, margin, top, left)
- DOM reads and writes must be batched separately to avoid forced synchronous layouts
- Each frame must complete all work within the frame budget (16.7ms at 60fps)
- requestAnimationFrame must be used for visual updates, not setTimeout
- Offscreen content must be painted only when needed (layers, containment)

## Failure Modes
- Layout thrashing — interleaved read/write DOM access causing multiple reflows
- Layer explosion — promoting too many elements to GPU layers, exhausting memory
- Frame budget overshoot — JavaScript execution exceeding 16.7ms, dropping frames
- Unnecessary paints — animating properties that trigger full-page repaints
- Ignoring compositor-only properties — animating with JavaScript instead of CSS

## Checklist
- [ ] All animations use only transform and opacity (GPU-composited)
- [ ] DOM reads and writes are batched into separate phases
- [ ] Frame budget analysis shows <16.7ms per frame at 60fps target
- [ ] requestAnimationFrame is used for JS-driven visual updates
- [ ] No layout-triggering properties are animated
- [ ] Paint count is minimized via will-change and layer promotion where justified
- [ ] Virtual scrolling is used for lists exceeding 500 items
