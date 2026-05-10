---
name: build-web-apps-observability
description: Integrate logging, metrics, tracing for web applications (e.g., Sentry, LogRocket)
---

# Build Web Apps Observability

## Purpose
Provides a systematic approach to instrumenting web applications with logging, metrics, distributed tracing, and error tracking so that teams can detect, diagnose, and resolve production issues with minimal time to recovery.

## When to Use
- Setting up error monitoring in a new or existing web application for the first time
- Integrating a third-party observability service (Sentry, LogRocket, Datadog, OpenTelemetry)
- Adding structured logging and metric collection to support SLOs and alerting
- Diagnosing a recurring production issue that lacks sufficient telemetry
- Configuring real user monitoring (RUM) for performance and error data

## When Not to Use
- The application is in early prototyping and has no production deployment
- Team is already drowning in alerts and needs to reduce noise before adding more instrumentation
- Observability is handled entirely by the infrastructure layer (cloud watch, k8s logging) with no frontend data needed

## Inputs
- SLOs and alerting thresholds (error budget, p95 latency, availability target)
- Service architecture diagram showing upstream dependencies and data flows
- Existing error tracking service credentials and API keys
- Compliance requirements for log retention and data privacy (PII masking)

## Outputs
- Instrumented frontend and backend code sending structured logs, metrics, and traces
- Error tracking integration with source maps and release tracking
- Dashboards in the observability platform showing error rates, latency, and traffic
- Alert rules configured with appropriate severity and notification channels
- Documented runbook for common failure scenarios

## Rules
- Never log sensitive user data (passwords, tokens, PII); implement a sanitization layer before emitting logs
- Source maps must be uploaded to the error tracker during CI/CD, never exposed publicly in production
- Every error sent to the tracker must include a sufficient breadcrumb trail (user action, component stack, network request)
- Traces must sample 100% of errors and at most 10% of successful requests to manage cost
- Alert thresholds must include a minimum evaluation window (at least 5 minutes) to avoid flapping

## Failure Modes
- Over-instrumentation causing performance degradation from too many telemetry calls
- Missing PII scrubbing resulting in compliance violations
- No source maps uploaded, making stack traces useless for debugging
- Alerts configured without proper deduplication, causing alert fatigue
- Ignoring client-side errors because they lack sufficient context to reproduce

## Checklist
1. Choose observability providers (error tracking, logging, RUM, tracing) and set up accounts
2. Instrument backend with structured logging (correlation IDs, request context, severity levels)
3. Integrate frontend error tracker (Sentry/LogRocket) with source map upload in CI/CD
4. Add performance tracing for critical user journeys (page load, checkout, search)
5. Create dashboards tracking error rate, p50/p95 latency, traffic volume, and availability
6. Set up alerts with appropriate severity, deduplication, and notification channels
7. Implement PII sanitization middleware for logs and error payloads
8. Document runbooks for top 3 failure modes (high error rate, latency spike, dependency down)
9. Test alert delivery by triggering a known error in staging
