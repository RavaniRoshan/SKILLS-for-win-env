---
name: build-web-apps-dashboard
description: Design and build data-rich dashboards with appropriate layouts and widgets
---

# Build Web Apps Dashboard

## Purpose
Provides structured guidance for designing and implementing data-rich dashboard interfaces that present key metrics, trends, and actionable insights through well-organized layouts and interactive widgets.

## When to Use
- Building a new dashboard from scratch for monitoring or analytics
- Redesigning an existing cluttered or low-performance dashboard
- Selecting chart types, data tables, or visualization components for a screen
- Implementing filtering, date-range selection, or drill-down interactions

## When Not to Use
- Building a simple read-only list or single‑metric display (use a standard page instead)
- The primary user need is content consumption (blog, docs) rather than data analysis
- Requirements call for a real-time collaborative spreadsheet rather than a dashboard

## Inputs
- Source of truth for each metric (API endpoints, database queries, or webhook payloads)
- Wireframes or mockups showing layout zones and widget placements
- Design tokens (color palette, typography, spacing) for consistent theming
- User personas and permission model (who can see which widgets)

## Outputs
- Dashboard page with responsive grid layout and accessible interactive widgets
- Data-fetching layer with caching, refetch intervals, and error/loading states
- Filter bar supporting date ranges, global search, and dimension selectors
- Exportable snapshot or report mechanism for key views

## Rules
- Every widget must display its last-refreshed timestamp and a loading skeleton while fetching
- Dashboard must gracefully degrade on viewports narrower than 320px – widgets should stack vertically
- Avoid auto-refresh intervals shorter than 30 seconds unless the data source requires sub-minute freshness
- Never expose raw database errors or internal IDs in widget tooltips or labels

## Failure Modes
- Too many widgets on one screen causing cognitive overload and slow render performance
- Missing error boundaries – one failing widget takes down the entire dashboard
- Over-fetching data on every filter change without debouncing or batching
- Widgets that don't communicate their data source or refresh policy to the user

## Checklist
1. Define the primary persona and the top 3 decisions the dashboard must support
2. Sketch a layout grid and assign each metric or chart to a zone
3. Choose chart types that match the data (time series, categorical, distribution, etc.)
4. Implement data fetching with loading skeletons and error fallbacks per widget
5. Add a filter bar that updates all visible widgets without full-page reload
6. Verify responsiveness: stack widgets vertically at mobile widths
7. Add last-refreshed timestamps and optional manual refresh buttons
8. Test with realistic data volumes to catch performance bottlenecks
9. Document the refresh cadence and data source for each widget
