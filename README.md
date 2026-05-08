# Improved Fault Detection and Diagnosis using Graph Auto Encoder and Attention-based Graph Convolution Networks

**Published in:** Digital Chemical Engineering, Vol. 11, 2024, 100158

**Authors:** Parth Brahmbhatt, Rahul Patel, Abhilasha Maheshwari, Ravindra D. Gudi

**DOI:** [10.1016/j.dche.2024.100158](https://doi.org/10.1016/j.dche.2024.100158)

---

## Overview

This repository contains the code for a graph neural network-based framework for **Fault Detection and Diagnosis (FDD)** of multivariate sensor data in chemical process systems, demonstrated on the Tennessee Eastman Process (TEP) benchmark.

Two complementary models are proposed:

1. **GAE (Graph Auto Encoder)** — unsupervised fault *detection* using Mahalanobis Distance (MD) thresholding on reconstruction error
2. **ASTGCN (Attention-based Spatial Temporal Graph Convolution Network)** — supervised fault *diagnosis* (20-class classification)

Both models leverage a **knowledge-based graph** constructed from the TEP process topology (52 nodes, 84 edges), which captures spatial relationships between sensors and manipulated variables.

---

## Results

### Fault Detection (Table 3 in paper)

| Method | MD Threshold | FDR | FAR | F1 Score |
|--------|-------------|-----|-----|----------|
| **GAE (Proposed)** | 57 | **0.99** | 0.09 | **0.97** |
| AE (Baseline) | 70 | 0.979 | 0.0818 | 0.96 |

### Fault Diagnosis (Table 4 in paper)

| Method | Parameters | Accuracy | Precision | Recall | F1 Score |
|--------|-----------|----------|-----------|--------|----------|
| **ASTGCN (Proposed)** | 315,523 | **0.9763** | **0.9765** | **0.9763** | **0.9763** |
| GCN | 409,877 | 0.9556 | 0.9558 | 0.9556 | 0.9555 |
| 1DCNN | 30,676 | 0.8741 | 0.8780 | 0.8741 | 0.8731 |
| LSTM | 860,948 | 0.8364 | 0.8454 | 0.8364 | 0.8391 |
| XGBoost | N/A | 0.8030 | 0.8248 | 0.8030 | 0.8117 |

---

## Repository Structure

```
TEP-FDD-GAE-ASTGCN/
├── data/
│   ├── Adj_TEP.csv           # Knowledge-based adjacency matrix (52 nodes, 84 edges)
│   └── download_data.md      # Instructions to download TEP dataset from Harvard Dataverse
├── figures/
│   ├── GAE_MD_vs_time_fault2.png    # MD variation over time (Fig. 10 in paper)
│   ├── GAE_MD_histogram.png          # MD histogram for normal vs faulty data
│   ├── 1DCNN_training_curve.png      # 1DCNN baseline training
│   └── 1DCNN_results.png             # 1DCNN baseline results
├── notebooks/
│   ├── 01_data_preparation.ipynb        # Load .RData → train/test/cv CSV
│   ├── 02_GAE_data_preparation.ipynb    # Prepare fault-free data for GAE training
│   ├── 03_GAE_fault_detection.ipynb     # Proposed GAE + MD thresholding (Section 3.2)
│   ├── 04_ASTGCN_fault_diagnosis.ipynb  # Proposed ASTGCN classifier (Section 3.3)
│   ├── 05_baseline_AE.ipynb             # Auto-Encoder baseline (fault detection)
│   ├── 06_baseline_XGBoost.ipynb        # XGBoost baseline (fault diagnosis)
│   ├── 07_baseline_LSTM.ipynb           # LSTM baseline (fault diagnosis)
│   ├── 08_baseline_1DCNN.ipynb          # 1D-CNN baseline (fault diagnosis)
│   ├── 09_baseline_GCN.ipynb            # GCN baseline (fault diagnosis)
│   └── 10_results_analysis.ipynb        # Reproduce Tables 3–5 from the paper
└── requirements.txt
```

---

## Dataset

The **Extended Tennessee Eastman Process (TEP)** dataset is used. It contains:
- 52 process variables (41 measurements + 11 manipulated variables)
- 21 classes: Fault 0 (normal) + Faults 1–20
- Training: 500 samples × 25 simulation runs per fault
- Testing: 960 samples × 10 simulation runs per fault

See [data/download_data.md](data/download_data.md) for download instructions.

---

## Model Hyperparameters

### GAE (Fault Detection)
| Parameter | Value |
|-----------|-------|
| Architecture | ChebyNet encoder-decoder |
| Chebyshev order K | 2 |
| Encoder layers | 52×64 → 52×16 → 52×4 → 52×1 |
| Optimizer | Adam (lr=0.001) |
| Loss | Huber |
| Batch size | 256 |
| Epochs | 50 |
| MD Threshold (TH) | 57 |
| Moving window | 500 |

### ASTGCN (Fault Diagnosis)
| Parameter | Value |
|-----------|-------|
| ST Blocks | 2 |
| Chebyshev order K | 3 |
| Chebyshev/time filters | 128 |
| Dense neurons | 256 |
| Window size | 20 |
| Optimizer | Adam + StepLR (lr=0.001, decay=0.8, step=20) |
| Loss | Categorical Cross-Entropy |
| Batch size | 256 |
| Epochs | 200 |
| Trainable parameters | 315,523 |

---

## How to Run

**Step 1 — Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 2 — Download the TEP dataset**

Follow the instructions in [data/download_data.md](data/download_data.md).

**Step 3 — Prepare data**
```
Run: notebooks/01_data_preparation.ipynb
     notebooks/02_GAE_data_preparation.ipynb
```

**Step 4 — Train and evaluate**
```
Fault Detection:  notebooks/03_GAE_fault_detection.ipynb
Fault Diagnosis:  notebooks/04_ASTGCN_fault_diagnosis.ipynb
Baselines:        notebooks/05–09_baseline_*.ipynb
Results:          notebooks/10_results_analysis.ipynb
```

---

## Knowledge-Based Graph

The graph is constructed from the TEP process topology following these rules (Section 4.2 in paper):
- Nodes: all 52 sensor/manipulated variable nodes
- Edges: connected when process measurements share a direct downstream flow connection
- Result: 52 nodes, 84 directed edges (stored undirected in `data/Adj_TEP.csv`)

---

## Citation

```bibtex
@article{brahmbhatt2024improved,
  title={Improved fault detection and diagnosis using graph auto encoder
         and attention-based graph convolution networks},
  author={Brahmbhatt, Parth and Patel, Rahul and Maheshwari, Abhilasha
          and Gudi, Ravindra D.},
  journal={Digital Chemical Engineering},
  volume={11},
  pages={100158},
  year={2024},
  publisher={Elsevier},
  doi={10.1016/j.dche.2024.100158}
}
```

---

## Computational Environment

Experiments were conducted on:
- Intel Core i9-12900 CPU, 16 GB RAM
- NVIDIA GeForce GTX 1660 SUPER GPU (6 GB)
- PyTorch 1.12.1 + CUDA 11.6
