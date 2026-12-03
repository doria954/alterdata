# AlterData — Apprenticeship Data Analysis

AlterData is a time-series analysis project built around monthly French apprenticeship contract data. It cleans and explores official DARES statistics, compares forecasting baselines, and produces monthly forecasts and error summaries.

## Problem and approach

The project studies how apprenticeship contract volumes evolve over time and whether simple regression models improve on a naïve forecast. The notebook covers date parsing, monthly aggregation, exploratory plots, temporal evaluation, and forecasts for 2025.

## Technologies and structure

- Python, pandas, NumPy
- Matplotlib and Seaborn
- scikit-learn (`LinearRegression`, `Ridge`, `RandomForestRegressor`)
- Jupyter Notebook

```text
notebooks/AlterData_Analyse_DARES.ipynb  analysis and model comparison
README.md                                project, data, and result notes
requirements.txt                         Python dependencies
```

Notebook outputs, source spreadsheets, cleaned data, predictions, charts, and office documents are excluded from this repository preparation. The notebook’s execution outputs have been removed to avoid publishing local data extracts or environment details.

## Data access

The project’s input data are published by DARES. Download the relevant apprenticeship-contract tables from the [official DARES data page](https://dares.travail-emploi.gouv.fr/donnees/le-contrat-dapprentissage), review the source’s current terms, and keep the downloaded spreadsheets outside Git. No source or derived datasets are redistributed here.

The notebook currently reads `new_cap_tot_ent.xlsx` from its working directory. Download the matching DARES source file and place it in a local working copy before execution.

## Setup and execution

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
jupyter notebook notebooks/AlterData_Analyse_DARES.ipynb
```

Run the notebook from the project root so its relative input path resolves. The checked-in preparation intentionally contains source code only; generated CSVs and plots are not produced until the notebook is run.

## Recorded results

The local `Backtesting_2022_2025.csv` was inspected before its exclusion. It records annual mean absolute error (MAE), in contract counts, for four yearly backtests:

| Year | Naïve | Ridge | Random Forest |
| --- | ---: | ---: | ---: |
| 2022 | 9,704.92 | 4,570.83 | 24,466.69 |
| 2023 | 2,998.67 | 10,167.39 | 19,664.46 |
| 2024 | 5,206.67 | 7,457.19 | 15,563.86 |
| 2025 | 4,468.00 | 11,937.47 | 12,269.50 |

Across those four recorded annual MAEs, the arithmetic means are 5,594.57 (naïve), 8,533.22 (Ridge), and 17,991.13 (Random Forest). These are local result snapshots, not a guarantee of future performance. In this recorded comparison, the naïve baseline has the lowest 2025 error and lowest four-year mean; the more complex models do not consistently improve the baseline.

## Limitations

- The source notebook is exploratory and assumes a specific input workbook and sheet layout.
- The documented results cover four annual backtests and one 12-month forecast year; they do not establish robust long-horizon performance.
- No license is declared for project code. Source data remain subject to DARES terms and are not included.
