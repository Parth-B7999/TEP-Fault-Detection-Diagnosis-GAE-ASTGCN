# TEP Dataset Download Instructions

This project uses the **Extended Tennessee Eastman Process (TEP)** simulation dataset.

## Source

The dataset is publicly available from Harvard Dataverse:

> Rieth, C.A., Amsel, B.D., Tran, R., Cook, M.B. (2017).
> **Additional Tennessee Eastman Process Simulation Data for Anomaly Detection Evaluation.**
> Harvard Dataverse.
> https://doi.org/10.7910/DVN/6C3JR1

## What to Download

Download the four `.RData` files:

| File | Description | Size |
|------|-------------|------|
| `TEP_FaultFree_Training.RData` | Normal operation, training (500 runs × 500 samples) | ~100 MB |
| `TEP_FaultFree_Testing.RData` | Normal operation, testing (500 runs × 960 samples) | ~190 MB |
| `TEP_Faulty_Training.RData` | 20 faults × 500 runs × 500 samples | ~2 GB |
| `TEP_Faulty_Testing.RData` | 20 faults × 500 runs × 960 samples | ~3.8 GB |

## Dataset Description

- **52 process variables**: 41 process measurements (`xmeas_1` – `xmeas_41`) + 11 manipulated variables (`xmv_1` – `xmv_11`)
- **21 classes**: Fault 0 (normal) + Faults 1–20 (see Table 1 in paper for descriptions)
- **Sampling interval**: 3 minutes
- **Training duration**: 25 hours per simulation run (500 samples); fault introduced at hour 1
- **Testing duration**: 48 hours per simulation run (960 samples); fault introduced at hour 8

## After Downloading

Place the four `.RData` files in the `data/` folder:

```
data/
├── Adj_TEP.csv
├── TEP_FaultFree_Training.RData   ← place here
├── TEP_FaultFree_Testing.RData    ← place here
├── TEP_Faulty_Training.RData      ← place here
├── TEP_Faulty_Testing.RData       ← place here
└── download_data.md
```

Then run **`notebooks/01_data_preparation.ipynb`** to generate `train.csv`, `test.csv`, and `cv.csv`.

> **Note:** The `.RData` files and generated CSVs are excluded from this repository via `.gitignore` due to their large size.
