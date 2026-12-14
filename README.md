# Data Science Projects

This repository contains two rebuilt, beginner-to-intermediate data science projects. Each project has its own README, notebooks, source code, saved results, and screenshots.

## Projects

### Urban Mobility Demand Forecasting

Uses January 2024 New York City yellow taxi data to forecast hourly pickups by zone. It compares a same-hour-last-week baseline with LightGBM and XGBoost on a seven-day holdout of 43,680 zone-hour records. The weekly baseline achieved the lowest error: MAE 3.04 pickups and WAPE 18.76%. The project includes a FastAPI service and Streamlit dashboard.

[Open the Urban Mobility project](projects/urban_mobility/README.md)

### Fraud Detection with Transaction History

Uses the synthetic PaySim dataset to compare Logistic Regression, Random Forest, and XGBoost with chronological evaluation. Tabular XGBoost reached 0.9901 average precision on the held-out test set; adding account-history features did not improve that score. The local project also includes a FastAPI scoring service and Streamlit dashboard; their source files are kept locally and are not included in the GitHub project folder.

[Open the Fraud Detection project](projects/fraud_detection/README.md)

## Repository layout

- `projects/urban_mobility/` — notebooks, Python source, forecast results, metrics, and dashboard screenshots.
- `projects/fraud_detection/` — notebooks, saved metrics, graph figures, and screenshots. The API/dashboard code and guides remain in the local project copy.
- The earlier notebooks from `projects/notebooks/` are now organized in the [Data Analytics Portfolio](https://github.com/Revanth-Chetpelli/data-analytics-portfolio). The duplicate Sonar classification notebook is listed once there.

Each project README explains the files included in its GitHub folder and the local setup steps. Downloaded raw data, generated working data, local virtual environments, and model binaries are excluded from the repository; follow each README to recreate required local files.
