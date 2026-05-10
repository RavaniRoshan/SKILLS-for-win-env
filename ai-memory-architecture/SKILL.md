---
name: ai-memory-architecture
description: Design persistent, summarized memory for long-running agents.
---

# AI Memory Architecture

## Purpose
Design memory systems that enable AI agents to retain, recall, and synthesize information across sessions, conversations, and extended task executions without exhausting context windows.

## When to Use
- Building agents that operate over multiple sessions or days
- Agent needs to remember user preferences, history, or task state
- Context window fills up during long conversations and critical information is lost
- Multiple agents share a common knowledge base about users or tasks
- Implementing memory summarization, retrieval, or hierarchical storage

## When Not to Use
- Stateless single-turn interactions where no history is needed
- The context window comfortably accommodates the entire conversation
- Privacy or data retention policies prohibit persistent storage
- The task is purely transactional with no need for personalization

## Inputs
- Types of information to remember (user preferences, task state, conversation history)
- Retention policies and data expiration requirements
- Context window size of the agent's model
- Expected conversation length and frequency of interactions
- Privacy and compliance constraints on stored data
- Access patterns (write-heavy, read-heavy, bursty)

## Outputs
- Memory architecture design with tiers (working, episodic, semantic, procedural)
- Storage schema and serialization format for each memory tier
- Summarization strategy and trigger conditions for memory consolidation
- Retrieval strategy for surfacing relevant memories to the agent
- Eviction and expiration policies aligned with retention requirements

## Rules
- Never store raw conversation history indefinitely; always summarize
- Working memory must fit within the agent's context window at all times
- Memories must be retrievable by semantic content, not just by timestamp
- Every stored memory must include a timestamp and confidence score
- Users must be able to inspect, correct, or delete their stored memories

## Failure Modes
- Memory bloat: too many stored facts degrade retrieval precision and increase latency
- Summarization drift: repeated summarization loses detail and distorts original meaning
- Stale memory: agent acts on outdated information without checking recency
- Cross-user leakage: shared memory stores mix information between users

## Checklist
1. Categorize memory types (episodic, semantic, procedural, working)
2. Define retention periods and eviction policies for each category
3. Design working memory schema optimized for the agent's context window
4. Implement semantic retrieval from long-term memory with recency scoring
5. Design summarization pipeline with triggers for consolidation
6. Build user-facing memory inspection and correction interface
7. Test recall accuracy after at least 50 interaction turns
8. Validate privacy controls prevent cross-user information leakage
