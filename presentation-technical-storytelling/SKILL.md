---
name: presentation-technical-storytelling
description: Translate complex technical content into engaging, accessible narratives for non-expert audiences.
---

# Presentation Technical Storytelling

## Purpose
Bridge the gap between technical depth and audience understanding by framing engineering concepts in relatable terms without sacrificing accuracy.

## When to Use
- Presenting to non-technical stakeholders (executives, clients, cross-functional partners)
- Explaining architecture decisions, trade-offs, or technical debt
- Demo days, investor pitches, or internal tech talks with mixed audiences
- Writing developer blog posts or conference talk proposals

## When Not to Use
- Deep-dive technical reviews where the entire audience are domain experts
- Code reviews or architecture decision records (ADRs)
- Situations where precision requires formal specification language

## Inputs
- Technical concept or system to explain
- Target audience technical level
- Key takeaway(s) the audience must remember
- Known audience misconceptions or pain points

## Outputs
- Story-framed explanation of the technical concept
- Visual metaphor or analogy validated for accuracy
- Slide deck or talk script in plain language

## Rules
- Every technical term introduced must be defined in plain language immediately
- At most one unfamiliar technical term per slide
- Analogies must be explicitly bounded—state where they break down
- Code, architecture diagrams, and data schemas must be accompanied by a plain-English walkthrough
- No more than 20% of slides may contain raw code or technical schematics

## Failure Modes
- Analogy is misleading or technically incorrect in important ways
- Oversimplification causes stakeholders to make wrong decisions
- Jargon is defined once but then used repeatedly without reinforcement
- Engineers in the audience feel the content is patronizing

## Checklist
1. Identify the audience technical baseline and the top 3 takeaways
2. Select a central metaphor or analogy that maps to the core concept
3. Define every technical term in plain language on first use
4. Replace or annotate every code snippet with a plain-English explanation
5. Check each slide for jargon density—max one new term per slide
6. Validate analogies with a domain expert for accuracy and boundaries
7. Test the narrative with someone at the target technical level
