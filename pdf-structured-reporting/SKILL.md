---
name: pdf-structured-reporting
description: Automated report generation with consistent templates and data embedding
---

# PDF Structured Reporting

## Purpose
Enable automated, repeatable generation of PDF reports that embed live or batch data into consistent templates, suitable for dashboards, compliance docs, and operational summaries.

## When to Use
- Generating periodic reports (daily, weekly, monthly) with structured data from APIs or databases
- Creating compliance or audit reports that must follow a fixed format every cycle
- Producing client-facing or internal reports that combine charts, tables, and narrative sections
- Automating report distribution via email, Slack, or cloud storage

## When Not to Use
- One-off, manually written reports (use pdf-knowledge-packaging)
- Reports requiring complex interactive elements better suited to a web dashboard
- Designing report templates and visual styles (use pdf-content-design)

## Inputs
- Data sources (SQL queries, API endpoints, CSV files, spreadsheets)
- Report frequency and distribution list
- Template design (from pdf-content-design) and data-to-template field mapping
- Visualization specifications (chart types, colors, dimensions)

## Outputs
- Automated report generation script or configuration
- Generated PDF report with embedded data, charts, and tables
- Distribution configuration (email recipients, Slack channels, S3 bucket)
- Schedule trigger (cron job, scheduled CI pipeline, cloud scheduler)

## Rules
- Data freshness must be verifiable — each report must include a generation timestamp and data date range
- Reports must handle empty data gracefully — show "No data for this period" rather than blank pages
- PII and sensitive data must be filtered before report generation; reports must never contain raw secrets
- Chart rendering must fall back to a text table if image generation fails
- Output filename must include the report date and a version or generation ID for traceability

## Failure Modes
- Data source is unreachable and the report generates with stale or empty data (add data validation step)
- Chart rendering fails silently and produces a broken image (use fallback text table)
- Report size grows unboundedly as data accumulates (paginate and cap row counts)
- Timezone mismatches between data source and report timestamp (standardize on UTC)

## Checklist
- Verify data source connectivity and query results before generating the report
- Confirm the template renders correctly with both minimal and maximum data volumes
- Check that charts and tables are rendering correctly in the output PDF
- Validate that PII or sensitive columns are excluded from the report
- Test the distribution step — confirm recipients receive the report
- Set up monitoring or logging to detect report generation failures
- Document the data sources, frequency, and template version in the repository
