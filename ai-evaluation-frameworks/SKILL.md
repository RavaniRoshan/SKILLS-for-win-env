---
name: ai-evaluation-frameworks
description: Systematic methods to evaluate AI outputs with rubrics and benchmarks.
---

# AI Evaluation Frameworks

## Purpose
Establish repeatable, objective evaluation processes to measure AI output quality across dimensions like accuracy, safety, coherence, and task completion.

## When to Use
- Launching a new AI feature and need to establish a quality baseline
- Comparing multiple models, prompts, or system configurations
- Detecting regressions after system changes
- Building automated quality gates for CI/CD deployment pipelines
- Producing compliance or audit evidence for regulated environments

## When Not to Use
- Subjective quality assessment is sufficient (e.g., casual prototyping)
- The output cannot be meaningfully evaluated by any rubric (fully creative/artistic)
- Evaluation cost exceeds the value of catching failures
- The system is in early exploration and iteration speed matters more than rigor

## Inputs
- Model outputs and corresponding ground truth or expected outputs
- Evaluation dimensions and their relative importance weights
- Rubric definitions with score anchors and examples for each level
- Test dataset representative of production traffic distribution
- Deployment context (latency, cost, and throughput constraints)
- Stakeholder quality thresholds and acceptable failure rates

## Outputs
- Multi-dimensional quality scores with per-dimension breakdowns
- Pass/fail decisions against pre-defined quality thresholds
- Comparison reports across model versions, prompts, or configurations
- Edge case catalog with failure examples and severity ratings
- Automated evaluation pipeline specification for CI/CD

## Rules
- Every evaluation must use a held-out test set never seen during development
- AI-as-judge evaluations must themselves be validated against human raters
- At least two independent evaluation methods must agree for critical decisions
- Evaluation criteria must be defined and frozen before any outputs are examined
- Always report confidence intervals, never just point estimates

## Failure Modes
- Rubric overfitting: evaluation metrics that reward superficial patterns over true quality
- Judge contamination: the evaluation model is biased toward styles it was trained on
- Annotation inconsistency: human raters apply criteria differently without calibration
- Metric fixation: optimizing for one metric (e.g., BLEU) while degrading others

## Checklist
1. Define evaluation dimensions and their relative weights with stakeholders
2. Create a labeled test dataset representative of production distribution
3. Write rubric descriptions with concrete score anchors (1-5 or similar)
4. Validate rubric with at least 3 human raters and measure inter-rater reliability
5. Choose primary and secondary evaluation methods (e.g., AI-judge + exact match)
6. Set pass/fail thresholds and confidence interval requirements
7. Run baseline evaluation on the current system
8. Implement automated pipeline and verify reproducibility across runs
