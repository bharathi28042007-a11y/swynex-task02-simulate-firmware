## Original-to-Output Workflow
1. Original inputs: `data/practice-data.csv` (24 records, 6 fields), `data/mock-input.json`, `data/data-dictionary.csv`
2. Simulator logic: `src/firmware_sim.py` (reads CSV rows, evaluates threshold state logic without silently replacing missing values, flags negative constraint violations)
3. Working output: `outputs/working-output.csv` (adds `simulated_state`)

## Setup & Reproduction
1. Ensure Python 3.10+ is installed (no external packages required).
2. Run from the repository root:
   ```bash
   python src/firmware_sim.py
