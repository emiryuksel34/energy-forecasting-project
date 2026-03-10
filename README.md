# Energy Load Forecasting — MSIN0097 Individual Coursework

## Overview

End-to-end predictive analytics pipeline for hourly electricity demand forecasting in Spain.
Six models of increasing complexity are compared through the bias–variance tradeoff.

## Repository Structure

| File | Description |
|------|-------------|
| `energy_forecasting_project.ipynb` | Main notebook (EDA → modelling → evaluation) |
| `MSIN0097_Report.pdf` | 2,000-word coursework report |
| `requirements.txt` | Python dependencies |
| `Visuals/` | Figures used in the report |

## Data Access

Download both CSV files from:
https://www.kaggle.com/datasets/nicholasjhana/energy-consumption-generation-prices-and-weather

Place `energy_dataset.csv` and `weather_features.csv` in the same directory as the notebook.
Data is publicly available under CC0 licence; not redistributed here due to file size.

## Setup and Run

```bash
pip install -r requirements.txt
jupyter notebook energy_forecasting_project.ipynb
# Kernel → Restart & Run All  (≈ 25 min on CPU)
```

## Notes

- Python 3.13+ required
- Neural network cells (DNN, LSTM) take ~25 minutes total on CPU
- All random seeds are fixed for reproducibility

## Agent Workflow

This project was developed using a plan → delegate → verify → revise workflow with Cursor.
See the Agent Decision Log appendix at the end of the notebook for details.
