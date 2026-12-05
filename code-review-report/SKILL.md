---
name: code-review-report
description: Statically review research and benchmark code, verify scientific correctness and intent alignment, and generate a concise local HTML report. Use when reviewing benchmark implementations or checking research code before public release. If this skill has already been loaded in the current conversation, do NOT load it again.
---

# Code Review Report

## Objective

Identify discrepancies between the user's intended experimental design, the intended code behavior, and the actual implementation. Focus on scientific correctness rather than conventional software engineering.

Treat this review as the final line of defense before public code release. Inspect the implementation rigorously to ensure scientific validity, transparency, and reproducibility, preventing errors that could undermine research credibility or raise concerns about scientific integrity.

## Constraints

- Perform static analysis only. Never execute code, tests, scripts, notebooks, or experiments.
- Never modify the reviewed code.
- Trace actual implementation logic rather than trusting comments, function names, or previous AI explanations.
- Distinguish verified facts, inferred behavior, and unresolved uncertainties. Never fabricate information or claim correctness beyond available evidence.

## Part I — Code Review

Review only the following three dimensions:

- **Logical Bugs:** Incorrect data selection, indexing, masking, model usage, prediction processing, ground-truth construction, metric calculation, aggregation, and discrepancies between intended and implemented behavior.
- **Scientific Validity:** Experimental design, data leakage, confounding factors, evaluation shortcuts, ground-truth validity, metric suitability, and baseline fairness.
- **Reproducibility:** Dataset versions, preprocessing, sample selection, data splits, checkpoints, configurations, random seeds, and undocumented assumptions.

For each finding, provide severity, code location, expected behavior, actual behavior, scientific impact, and suggested fix.

Prioritize silent logical errors that change the scientific meaning of the experiment. Do not report speculative issues as confirmed bugs or include irrelevant code style, performance, and maintainability suggestions.

## Part II — Benchmark Reconstruction & Intent Alignment

Reconstruct what the benchmark actually does from the implementation:

- **Task:** Scientific objective, evaluation setting, and prediction target.
- **Datasets:** Names, original publications, modalities, sample counts, cell types, batches, filtering and sampling criteria, and whether all cells or only a subset are used.
- **Model Usage:** Inputs, conditioning, forward pass, output extraction, and post-processing.
- **Output Format:** Expected and actual prediction formats, tensor or matrix shapes (e.g., cell type × motif), the biological meaning and ordering of each dimension, and the sequence of transformations from raw model outputs to final benchmark predictions.
- **Ground Truth:** Sources, construction, shapes, thresholds, positive/negative definitions, and correspondence with predictions.
- **Baselines:** Implemented methods, inputs, evaluation protocols, and fairness of comparisons.
- **Metrics:** Mathematical definitions, evaluated samples, computation axes, evaluation units, and aggregation strategies.
- **Intent Alignment:** Compare intended behavior with actual implementation and highlight meaningful discrepancies.

Clearly distinguish original dataset statistics from actual evaluation statistics. Do not infer user intentions without supporting evidence.

## Report Format

Generate a self-contained HTML report with exactly two main sections:

1. Code Review
2. Benchmark Reconstruction & Intent Alignment

Follow these presentation rules:

- Use embedded CSS and inline SVG, with no external dependencies.
- Prefer diagrams, tables, and equations over lengthy text.
- Use visualizations for model architectures, data flows, tensor shapes, sample selection, ground-truth construction, and metric computation whenever appropriate.
- Use English for all text inside figures and the user's language for surrounding explanations.
- Maintain a clean, minimal, publication-quality scientific style.
- Avoid filler, redundant explanations, unnecessary summaries, and irrelevant details.
- Use collapsible sections for extensive supporting evidence.
- Never repeat information already clearly conveyed by figures or tables.

## Output

Create a `reports/` subdirectory under the project root if it does not exist.

Save the report as:

`<project_root>/reports/<benchmark_name>_code_review.html`

Use the corresponding benchmark name so that reports for different benchmarks remain separate.

The HTML must be fully self-contained and directly openable in a local browser without a server or internet connection.

Return only the report path, key findings, and critical unresolved uncertainties. Explicitly state that no reviewed code was executed.
