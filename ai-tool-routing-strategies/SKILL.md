---
name: ai-tool-routing-strategies
description: Decide which tool or skill to invoke given user intent.
---

# AI Tool Routing Strategies

## Purpose
Design decision systems that map user intents and contextual signals to the correct tool, skill, or agent module with appropriate priority and fallback behavior.

## When to Use
- Agent has access to multiple tools and must select the right one dynamically
- Multiple skills could potentially handle a request and disambiguation is needed
- Routing decisions must consider cost, latency, or availability constraints
- Building a gateway, orchestrator, or meta-agent that dispatches to downstream systems
- Adding new tools and need to integrate them into the routing system

## When Not to Use
- Only one tool or skill exists (no routing decision needed)
- The LLM can reliably choose the correct tool in a single call
- Routing is purely rule-based with no need for dynamic decisions
- The system is experimental and hardcoded routing is acceptable

## Inputs
- User request or current task context
- Catalog of available tools with their capabilities, inputs, and constraints
- Routing history with success/failure rates per tool
- Current system state (load, latency, cost budget)
- User preferences or tenant-specific routing rules
- Available routing strategies (model-based, rule-based, hybrid)

## Outputs
- Selected tool or skill identifier with confidence score
- Routing rationale explaining the decision
- Fallback plan if the primary tool fails or is unavailable
- Input parameters transformed to match the target tool's schema
- Routing metrics for observability (decision time, confidence, outcome)

## Rules
- Every routing decision must include a measurable confidence score
- A fallback must always be defined before the primary route is attempted
- Never route to a tool that cannot handle the current input schema
- Routing decisions must be logged with full context for post-hoc analysis
- Ambiguous inputs must be resolved via clarification, not by routing to a default

## Failure Modes
- Over-routing: routing simple requests through complex orchestration unnecessarily
- Under-routing: routing requests that need multiple tools to a single tool
- Router hallucination: the routing layer invents tool names or capabilities
- Feedback loops: failed routes are retried infinitely without escalation
- Cascade failure: router fails and all downstream tools become unreachable

## Checklist
1. Catalog all available tools with their capabilities, inputs, and constraints
2. Define routing criteria and confidence thresholds for each tool
3. Choose routing strategy (model-based, rule-based, or hybrid) for the use case
4. Implement primary route with fallback tool(s) defined for each intent
5. Add input schema validation before routing to any tool
6. Implement clarification flow for ambiguous or low-confidence intents
7. Set up logging and observability for routing decisions and outcomes
8. Test routing with edge cases (out-of-scope, multi-intent, adversarial inputs)
