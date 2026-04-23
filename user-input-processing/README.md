# User-input-processing

This directory contains the testing artifacts, supporting evidence, and result records for the `User-input-processing` component used in the case study evaluation.

## Purpose

The goal of this folder is to keep the evaluation workflow clear, reproducible, and easy to reference when writing the research paper. It separates original inputs, derived outputs, protocol details, evidence, and final results so the full testing process can be traced from source data to reported findings.

## Results Spreadsheet

The consolidated testing and result records are maintained in the following Google Sheet:

- [User-input-processing Results Sheet](https://docs.google.com/spreadsheets/d/1j2msdLC5tAIbZSmLOTEL4ptoVky6QDn_zUMSIfiO3nw/edit?usp=sharing)

Use this spreadsheet as the main reference for case-level observations, measurements, and summary outcomes cited in the paper.

## Evaluation Workflow

1. Store the original test inputs in `data/raw-data/`.
2. Record the evaluation method and execution steps in `protocol/test-plan.md`.
3. Save transformed or derived outputs in `data/processed-data/`.
4. Keep screenshots and supporting evidence in `evidence/screenshots/`.
5. Store tables, logs, and figures in `results/`.
6. Summarize key findings in `results/result-summary.md`.

## Folder Structure

- `data/raw-data/`: Original dataset files used as component inputs.
- `data/processed-data/`: Cleaned, transformed, labeled, or generated data derived from the raw inputs.
- `protocol/`: Test plan, setup notes, evaluation procedure, and reproducibility details.
- `results/tables/`: Structured result tables, metric exports, and tabular summaries.
- `results/figures/`: Figures or charts used in reporting.
- `results/logs/`: Execution logs, run traces, or captured outputs.
- `evidence/screenshots/`: Visual evidence collected during testing.
- `notes/`: Analysis notes, interpretation, limitations, and drafting support for the paper.

## Recommended Research Use

- Keep raw inputs unchanged after collection.
- Place only derived artifacts in `processed-data/`.
- Use consistent case identifiers across raw files, screenshots, logs, and spreadsheet rows.
- Update the result summary after each major testing round.
- Use the Google Sheet and local files together so reported claims are easy to verify.

## Reproducibility Notes

When preparing the paper or revisiting the experiment, make sure the following remain aligned:

- dataset case IDs
- component version or commit
- evaluation procedure
- spreadsheet records
- local evidence files

This helps preserve a reliable link between the executed test cases and the final reported results.
