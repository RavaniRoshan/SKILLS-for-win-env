---
name: research-paper-distillation
description: Extract core contributions, methodology, results, and limitations from a research paper.
---

# Research Paper Distillation

## Purpose
Rapidly understand and communicate the essence of a paper without reading every detail. Distillation enables coverage of more literature, faster comparison across papers, and clearer identification of actionable insights.

## When to Use
- Reading a paper to determine if it is relevant for deeper study
- Summarizing a paper for colleagues who lack time to read the original
- Comparing multiple papers on the same topic
- Extracting specific technical details (architecture, hyperparameters, dataset) for reproduction
- Building a literature review or related-work section

## When Not to Use
- The full paper must be understood in detail (e.g., for peer review or replication)
- The paper is so poorly written that distillation would introduce more error than clarity
- The task requires critical engagement with mathematical derivations or proofs
- The paper is not yet published and may change substantially
- A high-quality summary already exists from a trusted source

## Inputs
- Full-text PDF or accessible HTML of the paper
- Any supplementary materials (code, datasets, appendices)
- Intended depth: quick scan (5 min), standard (20 min), or exhaustive (60+ min)
- Target audience expertise level
- Specific questions the distillation should answer

## Outputs
- Bibliographic reference with DOI or arXiv ID
- Problem statement and motivation (1-2 sentences)
- Core contribution(s) — what new knowledge does this paper add?
- Methodology overview with key design choices
- Results summary: main quantitative findings with effect sizes, not just directional claims
- Limitations and caveats explicitly called out
- Assessment of reproducibility and available artifacts (code, data)

## Rules
- The distillation MUST distinguish between what the paper claims and what the reviewer infers
- Technical claims MUST be preserved with their original precision — no dumbing down that changes meaning
- Limitations MUST be extracted from the paper itself, not invented by the distiller
- Quantitative results MUST be reported with their uncertainty measures
- The distillation's confidence in each claim MUST be rated based on the paper's evidence quality

## Failure Modes
- Inferring causation from correlation reported in the paper
- Eliding uncertainty: reporting a point estimate without its confidence interval
- Missing the main contribution: focusing on incremental results while ignoring the key insight
- Confirmation bias: emphasizing results that align with the distiller's prior beliefs
- Out-of-context claims: reporting a finding without the conditions that limit its applicability

## Checklist
1. Record full citation with DOI/arXiv ID and version/date
2. State the problem and motivation in one sentence
3. List exactly 1-3 core contributions
4. Describe the methodology in 3-5 bullet points
5. Report all key quantitative results with uncertainty measures
6. Extract limitations directly from the paper (do not invent new ones)
7. Note availability of code, data, and pretrained models
8. Assess reproducibility: sufficient detail to replicate?
9. Rate overall quality and confidence (1-5 scale)
10. Flag any potential conflicts of interest or funding sources
