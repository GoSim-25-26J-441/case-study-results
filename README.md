# Case Study Results

This repository stores research-oriented test data, execution notes, and results for individual system components.

## Structure

- `components/`: One folder per evaluated component.
- `components/<component>/data/raw-data/`: Original input datasets used during testing.
- `components/<component>/data/processed-data/`: Cleaned or transformed datasets derived from the raw inputs.
- `components/<component>/protocol/`: Test plan, setup details, and execution procedure.
- `components/<component>/results/`: Tables, figures, logs, and summary outputs used in reporting.
- `components/<component>/evidence/`: Screenshots or other supporting artifacts.
- `components/<component>/notes/`: Analysis notes, interpretation, and paper-writing support material.

## Current Component

- `user-input-processing`

Keep raw data unchanged where possible. Put derived artifacts, summaries, and cleaned outputs in their own folders so the path from input to paper result stays easy to audit.
