# Late Deliveries Analysis (DataCo Smart Supply Chain)

How often orders arrive later than scheduled, where lateness concentrates, and whether the scheduled shipping times are realistic.

## Data

Dataset: *DataCo Smart Supply Chain for Big Data Analysis* (Kaggle).

The file `DataCoSupplyChainDataset.csv` is not included in this repository. To get it:
1. Download the dataset from Kaggle.
2. Place `DataCoSupplyChainDataset.csv` in the `data/` folder.

The file is encoded in Latin-1.

**[View the full notebook with results on nbviewer](https://nbviewer.org/github/jaureskangahSCOM/LateDeliveriesAnalysis/blob/main/notebooks/deliveries_analysis.ipynb)**

## Contents

- `notebooks/deliveries_analysis.ipynb`: full analysis, with explanations.
- `requirements.txt`: Python dependencies.

## Main results

- About 57% of shipments arrive later than scheduled (canceled shipments excluded).
- Lateness depends mainly on the shipping mode. First Class is late every time: the scheduled time is 1 day, the actual time is always 2.
- The rate is stable over time and almost identical across markets and categories.

## Data-quality warnings

- `Late_delivery_risk` equals the delivery outcome itself, so it cannot be used to predict lateness (data leakage). The notebook computes lateness directly.
- The near-uniform rates across markets and categories are unusual, and the origin of the dataset is not confirmed. The results should be read as an analytical exercise.

## Installation

```
pip install -r requirements.txt
jupyter notebook notebooks/deliveries_analysis.ipynb
```
