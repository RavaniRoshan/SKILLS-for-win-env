---
name: ai-context-engineering
description: Design optimal context windows, chunking, and information packing for LLMs.
---

# AI Context Engineering

## Purpose
Maximize the utility of limited context windows by strategically selecting, structuring, and positioning information so LLMs produce the best possible outputs.

## When to Use
- Designing system prompts that must fit within a fixed token budget
- Building RAG pipelines where context must be packed efficiently
- Debugging cases where the model ignores or misuses provided context
- Optimizing multi-turn conversations with growing context windows
- Choosing between model context sizes (e.g., 8k vs 32k vs 128k)

## When Not to Use
- The model performs adequately with raw, unprocessed context
- Token costs are not a concern and latency is not an issue
- The task requires no external context (pure reasoning or creative generation)
- Context window is already large enough to include all relevant data

## Inputs
- Available information sources (documents, logs, conversation history)
- Model's maximum context window size and observed effective range
- Task description defining what the model must produce
- Performance metrics for current context configuration
- Priority labels for each piece of information (essential, helpful, optional)

## Outputs
- Context structure template with section ordering and size limits per section
- Chunking strategy with optimal token allocation per information type
- Information prioritization rules for truncation under pressure
- Position optimization (primacy/recency placement of critical content)
- Context packing strategies (XML tagging, delimiters, structured formats)

## Rules
- Critical instructions must always appear at the beginning AND end of the context window
- Recency-biased models require the most important information in the last 25% of context
- Never exceed 80% of the model's maximum context window to leave room for generation
- Each distinct piece of information must be clearly delimited from others
- Avoid redundant information that wastes tokens without adding signal

## Failure Modes
- Lost-in-the-middle: critical information buried in the middle of a large context
- Token padding: verbose formatting that wastes precious context space
- Context overflow: the window fills up and the model loses earlier instructions
- Primacy overload: too much early context causes the model to lose focus on the task

## Checklist
1. Identify the model's effective context window (test observed vs. stated maximum)
2. List all information pieces and assign priority (essential / helpful / optional)
3. Order sections: critical instructions first, detailed data in middle, key reminders last
4. Allocate token budgets per section totaling no more than 80% of max context
5. Structure each information chunk with clear delimiters
6. Test truncation strategy by removing lowest-priority items first
7. Verify the model follows instructions from all three context positions (start, middle, end)
8. Benchmark output quality against a baseline with unoptimized context
