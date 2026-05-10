---
name: research-benchmark-comparison
description: Fair, reproducible evaluation of methods against established baselines.
---

# Research Benchmark Comparison

## Purpose
Ensure rigorous, unbiased, and replicable comparisons when evaluating a new method, model, or system against existing approaches. Without structured benchmarking, evaluations risk cherry-picking results or misinterpreting significance.

## When to Use
- Evaluating a new algorithm, model, or system against published baselines
- Comparing multiple candidate solutions to select the best approach
- Validating reproducibility claims from a paper or report
- Preparing results for a publication, technical report, or review
- Assessing performance regressions after modifying an existing system

## When Not to Use
- The comparison would be purely qualitative or philosophical with no measurable metric
- No established baselines or standard datasets exist for the problem domain
- The evaluation would require proprietary data that cannot be disclosed
- A single anecdote or case study suffices for the intended audience
- Resource constraints prevent running baselines under fair conditions

## Inputs
- List of candidate methods or systems to compare
- Established baselines with published results or accessible implementations
- Standardized evaluation datasets and metrics for the domain
- Evaluation protocol (seed values, train/val/test splits, preprocessing steps, number of trials)
- Computational budget and hardware specifications

## Outputs
- Reproducible evaluation script or notebook with all configuration parameters
- Results table with mean, variance, and statistical significance tests
- Ablation studies isolating key differences between methods
- Visualizations (error bars, distribution plots, cost-benefit charts)
- Written summary of findings, including which differences are practically significant

## Rules
- All baselines MUST be run under identical hardware, software, and data conditions
- Random seeds MUST be controlled and reported for all stochastic components
- Statistical significance (p-value or confidence intervals) MUST be reported for all comparisons
- Any preprocessing, filtering, or exclusion criteria MUST be documented and applied uniformly
- Hyperparameter tuning effort MUST be comparable across methods
- Code, data splits, and exact configurations MUST be archived for reproducibility

## Failure Modes
- Unequal tuning effort: one method is extensively optimized while baselines use default parameters
- Data leakage: test set information influences training decisions
- Multiple comparisons problem: reporting only favorable metrics without correction
- Implementation bias: re-implementing a baseline poorly rather than using the author's code
- Metric shopping: choosing the evaluation metric after seeing results

## Checklist
1. Verify all methods are evaluated on the same train/val/test splits
2. Confirm random seeds are fixed and documented
3. Run each method at least 3-5 trials to estimate variance
4. Compute confidence intervals or p-values for head-to-head comparisons
5. Document hardware specs, library versions, and any environment differences
6. Archive exact run scripts or notebooks alongside results
7. Disclose any hyperparameter tuning budget differences
8. Inspect for data leakage in preprocessing pipelines
9. Apply multiple-metric correction if comparing across many metrics
10. Write a limitations section covering generalizability concerns
