---
name: ai-agent-task-planning
description: Decompose user requests into step-by-step agent execution plans.
---

# AI Agent Task Planning

## Purpose
Break down complex user requests into structured, executable step-by-step plans that an AI agent can reliably follow to produce correct outcomes.

## When to Use
- User request involves multiple steps, dependencies, or conditional branches
- Task requires coordination across multiple tools or external systems
- Single-shot prompting fails to produce correct results consistently
- Planning is needed before execution to estimate cost, time, or scope
- Building reusable plan templates for recurring workflows

## When Not to Use
- User request is a simple, single-step operation
- The agent can reliably handle the entire task in one model call
- The task is highly unpredictable and cannot be pre-structured
- Real-time latency requirements preclude a planning step

## Inputs
- Natural language user request or objective
- Catalog of available tools with their capabilities and constraints
- Context about the user's environment, permissions, and preferences
- Historical success/failure data for similar task types
- Resource constraints (token budget, time budget, cost limit)

## Outputs
- Ordered list of steps with clear dependencies and parallelism markers
- Tool-to-step mapping specifying which tool handles each step
- Conditional branching logic for error recovery and edge cases
- Estimated token cost and execution time for each step
- Validation criteria to verify each step completed successfully

## Rules
- Every plan must include explicit error recovery steps for at least the top 3 failure modes
- Parallel steps must have no data dependencies on each other
- Plans must respect the token budget allocated for the entire execution
- No step may assume access to tools not in the available catalog
- Plans must include a verification step confirming the final output satisfies the original request

## Failure Modes
- Over-decomposition: too many trivial steps inflate latency and token use
- Under-decomposition: steps that are too complex fail at the model level
- Missing dependencies: parallel steps that silently depend on each other
- Brittle branching: conditional logic that doesn't cover real-world edge cases

## Checklist
1. Parse the user request and identify all explicit and implicit sub-goals
2. Map each sub-goal to an available tool or agent capability
3. Order steps respecting data and execution dependencies
4. Identify steps that can execute in parallel and validate no hidden dependencies
5. Add conditional branches for top-3 likely failure modes
6. Estimate token cost and execution time; abort if over budget
7. Include a final validation step matching output to the original request
8. Review the plan against historical failures of similar tasks
