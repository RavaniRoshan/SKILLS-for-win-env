---
name: ai-agent-failure-analysis
description: Diagnose agent failures by analyzing logs, trajectories, and context.
---

# AI Agent Failure Analysis

## Purpose
Systematically diagnose why an AI agent produced incorrect, incomplete, or unexpected results by examining execution logs, decision trajectories, and contextual data.

## When to Use
- Agent returned an incorrect or hallucinated answer
- Agent failed to complete a multi-step task
- Agent went into an infinite loop or excessive retries
- Agent selected the wrong tool or skill for a subtask
- Agent produced inconsistent results across similar inputs
- Need to distinguish between model error, tool error, and prompt error

## When Not to Use
- The system is operating normally with expected outputs
- The failure is a clear infrastructure outage (network, API down, auth failure)
- Analyzing individual user behavior rather than agent behavior
- Performance benchmarking without specific failure patterns

## Inputs
- Agent execution logs (full trajectory with timestamps)
- Prompt templates and system instructions used
- Tool definitions and parameters available to the agent
- Ground truth or expected output for comparison
- Context window contents at key decision points
- Model configuration (temperature, max tokens, stop sequences)

## Outputs
- Root cause classification (model, prompt, tool, context, orchestration)
- Specific location of failure in the trajectory (step number, tool call)
- Reproducible reproduction steps or minimal failing input
- Recommended fix with priority and estimated impact
- Regression test case to prevent future occurrence

## Rules
- Never modify production systems based solely on analysis results
- Always capture the raw log before any sanitization or transformation
- Classify each failure into exactly one primary category
- Include timestamps for every decision point in the analysis report
- Verify the fix reproduces no regressions on previously passing cases

## Failure Modes
- Sampling bias: analyzing only obvious failures while ignoring subtle degradations
- Attribution error: blaming the model when the tool returned bad data
- Observer effect: logging changes alter agent timing or token availability
- Incomplete traces: missing steps due to log truncation or async gaps

## Checklist
1. Collect all raw logs and trajectories without modification
2. Identify the exact step where output diverged from expectation
3. Replay the trajectory step-by-step in a sandbox environment
4. Classify the root cause into one primary category
5. Verify the same input consistently produces the same failure
6. Isolate the minimal set of context/prompts needed to reproduce
7. Document the fix and add a regression test
8. Validate the fix against at least 10 previously passing cases
