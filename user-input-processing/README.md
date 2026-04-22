# User-input-processing

This folder contains the full testing and reporting flow for the `User-input-processing` component.

## Recommended Flow

1. Store the original test inputs in `data/raw-data/`.
2. Document the evaluation procedure in `protocol/test-plan.md`.
3. Save cleaned or generated intermediate outputs in `data/processed-data/`.
4. Save execution traces, logs, screenshots, and run evidence in `results/` and `evidence/`.
5. Summarize findings for the paper in `results/result-summary.md`.

## Folder Map

- `data/raw-data/`: Original datasets copied from the current local `Dataset` folder.
- `data/processed-data/`: Derived files, annotations, or normalized data.
- `protocol/`: Experimental setup, test cases, metrics, and run instructions.
- `results/tables/`: CSV, Markdown, or spreadsheet exports for reported metrics.
- `results/figures/`: Charts, diagrams, or paper-ready figures.
- `results/logs/`: Test execution logs or command outputs.
- `evidence/screenshots/`: Visual evidence captured during runs.
- `notes/`: Interpretation notes, limitations, and paper-writing support.

## Naming Guidance

- Keep test case names stable across data, logs, and tables.
- Prefer dated run folders if you execute the same protocol multiple times.
- Do not overwrite raw inputs after they are used in analysis.
