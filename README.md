# AMR Phase 2 — Genomic Prediction of Antimicrobial Resistance

**Working title:** Calibration and Shift-Aware Uncertainty for Genomic Prediction of Antimicrobial Resistance

This repository contains the reproducible code, notebooks, configuration, and research documentation for the Phase 2 *Escherichia coli* AMR project.

## Scope

- Organism: *Escherichia coli*
- Antibiotic tasks: ampicillin and ciprofloxacin
- Primary source: CABBAGE / EMBL-EBI AMR Portal
- Main research direction: probability calibration and uncertainty under label and lineage-associated distribution shift

## Current status

Initial genotype–phenotype integration has been completed in Colab and is being transferred to a local Windows development environment. The current preliminary integration produced:

- 261,295 genotype records and 23,544 unique `BioSample_ID` values.
- 454 distinct `genotype-amr_element_symbol` markers.
- 38,479 phenotype records across ampicillin (18,200) and ciprofloxacin (20,279).
- 26 sample–antibiotic groups with conflicting phenotype labels in the initial audit (13 per antibiotic); these groups were excluded from the preliminary labeled table.
- 31,901 genotype-matched phenotype observations and 17,798 unique matched samples.
- 37 repeated sample–antibiotic groups in the matched observations; their recorded categorical labels agreed.
- 31,864 unique sample–antibiotic pairs after preliminary deduplication.

These are **intermediate audit results**, not the final harmonised analysis dataset. AST harmonisation, MIC processing, breakpoint compatibility, metadata auditing, genome-assembly checks, and PopPUNK lineage assignment remain to be completed.

## Repository structure

```text
amr-phase2-genomic-resistance/
├── data/
│   ├── raw/                 # Original source files (not committed to Git)
│   └── processed/           # Locally generated intermediate datasets (not committed)
├── notebooks/               # Numbered, reproducible analysis notebooks
├── src/amr/                 # Reusable project code (to be added as workflows mature)
├── configs/                 # Experiment settings
├── reports/
│   ├── data_audit/          # Curated data-audit reports
│   └── progress/            # Short project progress notes
├── results/
│   ├── figures/
│   └── tables/
└── tests/                   # Data integrity tests
```

## Local setup (Windows)

Recommended initial environment: Python 3.13 (64-bit), VS Code, and the VS Code Python and Jupyter extensions. A project-specific virtual environment is used so dependencies do not affect other Python projects.

1. Install Python 3.13 (64-bit): https://www.python.org/downloads/windows/
2. Install VS Code: https://code.visualstudio.com/Download
3. In VS Code, install the **Python** and **Jupyter** extensions.
4. Open this project folder in VS Code.
5. Open a terminal in VS Code and run:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks environment activation, use the interpreter directly with `\.venv\Scripts\python.exe -m pip install -r requirements.txt`, or select `.venv` as the interpreter in VS Code.

6. Place the three source CSV files in `data/raw/` (see `data/raw/README.md`).
7. Open `notebooks/01_initial_data_audit_and_integration.ipynb`, select the `.venv` Python kernel, and run the cells from top to bottom.

## Local source data

The source CSVs are intentionally excluded from Git because they are large and may have source-specific redistribution conditions. Keep the original files in `data/raw/` on your computer. Do not commit raw or processed datasets to the repository.

## Working with GitHub

Use GitHub Desktop to clone this repository to your computer, or add this folder as a local repository and publish it. Commit code, notebooks, configuration, and curated documentation. Do not commit `.venv`, raw data, processed data, or large notebook output dumps.

Suggested commit messages:

- `Initialize local AMR Phase 2 project`
- `Add initial genotype-phenotype integration notebook`
- `Harmonise AST labels and MIC measurements`
- `Add PopPUNK lineage assignments`
- `Implement baseline AMR models`

## Scientific safeguards

- Preserve the original phenotype observations and raw MIC strings, including censoring qualifiers such as `<`, `<=`, `>`, and `>=`.
- Do not interpret a detected AMR marker as proof of phenotypic resistance.
- Do not map `intermediate` or `non-susceptible` to resistant/susceptible without a pre-specified, justified rule.
- Keep all isolates from the same sample or genomic cluster together when creating evaluation partitions.
- Do not use the preliminary binary table as the final model dataset until AST/MIC harmonisation and the data audit are complete.
