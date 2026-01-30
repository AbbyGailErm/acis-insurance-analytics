# ACIS Insurance Risk Analytics & Predictive Modeling

This repository contains exploratory data analysis (EDA), data version control (DVC) setup, and modeling work for AlphaCare Insurance Solutions (ACIS) car insurance data (Feb 2014–Aug 2015).

## Objectives (Interim)
- Perform EDA to understand risk and profitability drivers
- Establish reproducible dataset versioning using DVC

## Repository Structure
- `data/raw/` (DVC tracked, not committed to git)
- `data/processed/` (optional derived datasets)
- `notebooks/` Jupyter notebooks (EDA, experiments)
- `src/insurance_analytics/` reusable Python modules
- `plots/` exported figures
- `reports/` interim/final writeups

## Setup
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## DVC
This project uses DVC to track datasets.
Typical workflow:
```bash
dvc pull
```

## Running EDA
Open:
- `notebooks/01_eda.ipynb`