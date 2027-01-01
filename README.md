# PINN parameter estimation for fractional predator-prey models

Code for the paper "Memory Effects and Parameter Estimation in Fractional
Biological Systems via Physics-Informed Neural Networks".

| Notebook | Content |
|---|---|
| LV L1.ipynb | Lotka-Volterra, L1 scheme |
| LV L2.ipynb | Lotka-Volterra, L2 scheme |
| HT L1.ipynb | Holling-Tanner, L1 scheme |
| HT L2.ipynb | Holling-Tanner, L2 scheme |
| HT extra tests.ipynb | Ablation, other orders, sparse data, least squares |
| LV extra tests.ipynb | Lotka-Volterra at alpha = 0.9 and 0.7 |

Synthetic data are generated inside each notebook.

Requirements: Python 3.10, numpy, scipy, torch, matplotlib, pandas.
