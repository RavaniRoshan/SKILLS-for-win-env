---
name: writing-ai-system-explanations
description: Document AI architectures, model cards, system diagrams
---

# Writing AI System Explanations

## Purpose
Create clear, accurate documentation for AI systems that enables stakeholders to understand model behavior, limitations, and safety considerations, supporting regulatory compliance and responsible AI practices.

## When to Use
- Shipping a new ML model or AI-powered feature
- Updating an existing model with new training data or architecture changes
- Responding to an audit, compliance review, or regulatory inquiry
- Onboarding new team members to the AI system
- Publishing a model card or system card for public consumption

## When Not to Use
- For simple rule-based systems with no learned behavior
- When the model is a temporary experiment not used in production
- As a substitute for code comments or inline documentation

## Inputs
- Model architecture description and training methodology
- Training data sources, size, and preprocessing steps
- Evaluation results (accuracy, precision, recall, bias metrics)
- Known limitations, edge cases, and failure modes
- Intended use cases and prohibited use cases
- Version history and change log

## Outputs
- Model card or system card in the team's standard format
- Architecture diagram with component descriptions
- Data lineage and preprocessing documentation
- Evaluation benchmark results with interpretation
- Fairness, accountability, and transparency assessment
- Deployment and monitoring considerations

## Rules
- State the model's intended use and prohibited use explicitly
- Document training data composition, including known biases
- Report performance disaggregated by demographic groups where feasible
- Distinguish between evaluated capabilities and speculated capabilities
- Include a version number and date on every document revision

## Failure Modes
- Overselling capabilities — implying the model can do things it was not evaluated on
- Omitting training data provenance and selection bias
- Using unclear metrics or cherry-picking favorable evaluation results
- Writing for a technical audience only when the document needs to be cross-functional
- Failing to update documentation when the model is retrained or fine-tuned

## Checklist
1. Identify the target audience(s) for the explanation
2. Describe the problem the AI system solves and its approach
3. Document the model architecture with a clear diagram
4. Describe training data sources, size, labels, and preprocessing
5. Report evaluation metrics on held-out test data
6. Disaggregate results by relevant subgroups when data allows
7. List known limitations, edge cases, and expected failure modes
8. Specify intended use cases and explicitly prohibited use cases
9. Add version, date, and owner metadata to the document
10. Review with a cross-functional audience before publishing
