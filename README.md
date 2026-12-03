# AlterData — Apprenticeship Data Analysis

A time-series analysis of monthly French apprenticeship-contract trends using public DARES statistics.

## Recruiter overview

### The challenge
Monthly contract volumes vary over time. This project compares a naïve baseline with regression models to test whether added model complexity improves year-by-year forecasts.

### My contribution
I prepared the time-series notebook, explored the monthly data, compared a naïve baseline with Ridge and Random Forest regressors, and summarized annual forecast errors.

### Skills
Python · pandas · time-series data preparation · exploratory analysis · scikit-learn · backtesting · model evaluation · data visualization

### Recorded results
Annual mean absolute error (MAE), in contract counts, from the inspected local backtest result:

| Year | Naïve baseline | Ridge | Random Forest |
| --- | ---: | ---: | ---: |
| 2022 | 9,704.92 | 4,570.83 | 24,466.69 |
| 2023 | 2,998.67 | 10,167.39 | 19,664.46 |
| 2024 | 5,206.67 | 7,457.19 | 15,563.86 |
| 2025 | 4,468.00 | 11,937.47 | 12,269.50 |

For these four recorded annual MAEs, the mean is 5,594.57 (naïve), 8,533.22 (Ridge), and 17,991.13 (Random Forest). In this snapshot the naïve baseline has the lowest 2025 error and lowest four-year mean. These are local recorded results, not a forecast guarantee; result files are not included.

### Visual preview
AlterData is a notebook analysis, not a dashboard application. No authentic screenshot asset or notebook output was present in the published source snapshot.

## Technical overview

### Architecture
```mermaid
flowchart LR
  A[DARES apprenticeship workbook] --> B[Date parsing and cleaning]
  B --> C[Monthly time series]
  C --> D[Exploratory analysis]
  C --> E[Naive baseline]
  C --> F[Ridge regression]
  C --> G[Random Forest]
  D --> H[Plots and error summaries]
  E --> H
  F --> H
  G --> H
```

### Method and technologies
Python, pandas, NumPy, Matplotlib, and Seaborn support data preparation and analysis. scikit-learn provides Ridge and Random Forest. Annual backtesting is evaluated with MAE beside the naïve baseline. Descriptive exploration is separate from forecasting and error comparison.

- `notebooks/AlterData_Analyse_DARES.ipynb`: code-only notebook; output cells were removed before publication.
- `requirements.txt`: Python dependencies.

### Data, installation, and execution
The DARES input workbook is not redistributed. Download the matching apprenticeship-contract source from the [official DARES page](https://dares.travail-emploi.gouv.fr/donnees/le-contrat-dapprentissage), review its current terms, and place the workbook expected by the notebook in the working directory.
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook notebooks/AlterData_Analyse_DARES.ipynb
```
There is no automated test suite in this snapshot. The table above was checked against a local backtesting CSV that is not included; the published notebook has no execution outputs.

### Limitations
- The notebook assumes a specific workbook, sheet, and column layout.
- Results cover four annual backtests and one 12-month forecast year; they do not establish robust long-horizon performance.
- The naïve baseline outperformed both regressors on four-year mean MAE in the recorded snapshot.
- Source spreadsheets, cleaned data, predictions, charts, and other generated files are excluded.
- Project code has no declared license; source data remain subject to DARES terms.
