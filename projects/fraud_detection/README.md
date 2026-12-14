# Fraud detection with transaction history

This project uses the PaySim transaction dataset to identify transactions that may deserve fraud review. The local version includes notebooks, a FastAPI service, and a Streamlit dashboard. The GitHub copy keeps the notebooks and review materials.

## Project results

The dataset contains 6,362,620 transactions, with 8,213 fraud labels (about 0.13%). The evaluation uses chronological train, validation, and test periods to keep later transactions out of training.

On the held-out test period, tabular XGBoost reached **0.990076 average precision**. XGBoost with four account-history features reached **0.989810**. The difference is very small, and the simpler tabular model is used by the API.

Average precision is used because fraud is rare. It is not the same as accuracy, and these scores are specific to this synthetic dataset and time split.

## Screenshots

Dashboard preview:

![Fraud detection dashboard](screenshots/fraud_dashboard.png)

## Folder guide

```text
fraud_detection/
├── notebooks/            # Four notebooks, in run order
├── reports/              # Metrics and graph images
├── screenshots/          # Dashboard and API screenshots
├── .gitignore
├── requirements.txt
└── README.md
```

The GitHub copy contains the analysis notebooks, saved results, and screenshots. The VS Code settings, API/dashboard source, and project guides remain in the local project and are not included here.

The downloaded PaySim data, generated working data, virtual environment, and model binary stay local and are not included in this repository. The small `reports/model_metrics.json` file is kept because the local dashboard reads it to display model scores.

## Recreate the project in VS Code

1. Put the PaySim source file at `data/raw/paysim.csv`.
2. Create and activate a project virtual environment, then install packages:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Open and run notebooks `01` through `04` in order. In notebook 04, run the final evaluation cell and **“10. Save the model and dashboard results.”** This creates the local model and the small results file used by the local dashboard.
4. The API and dashboard run from the local project version. Their source files are intentionally not included in this GitHub copy.

## Notebook order

1. `01_data_audit.ipynb` — inspect the data, fraud imbalance, and possible leakage.
2. `02_data_preparation.ipynb` — prepare features and create chronological data splits.
3. `03_tabular_model.ipynb` — compare logistic regression, Random Forest, and XGBoost.
4. `04_graph_features.ipynb` — add earlier sender/receiver activity counts and compare XGBoost with and without them.

## Limitations

- PaySim is synthetic data, so this result does not establish real-world fraud performance.
- The data uses simulated steps rather than real transaction timestamps.
- The local API returns a review score. It does not make a final fraud decision.
- Raw data, generated features, the virtual environment, and the model binary are excluded from GitHub. Recreate them by following the steps above.

The project walkthrough and API guide remain available in the local project version.

The [existing Fraud Graph GitHub page](https://github.com/Revanth-Chetpelli/Revanth/tree/main/fraud-graph) is the previously published version. This refreshed `fraud_detection` package is the current project version in this repository.


## Account transaction graph

The notebook includes a small directed graph of sender-to-receiver transactions and a close-up of one fraud-involved account. Blue edges are labeled not fraud; red edges are labeled fraud in the dataset. These colors show dataset labels, not model predictions.

![Transaction neighborhood graph](reports/figures/account_neighborhood.png)
