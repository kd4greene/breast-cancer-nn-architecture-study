# Sizing Neural Networks for Breast-Cancer Diagnosis

**Does a bigger network diagnose better?** This project trains feed-forward neural networks on the Wisconsin Breast Cancer dataset (569 biopsies, 30 features) and compares five architectures under identical, leakage-safe conditions.

## Approach
- **Imbalance handled correctly:** a stratified train/test split, standardization fit on training data only, and **class weights** so the minority class isn't ignored
- **Five architectures:** from a single small hidden layer up to 256-unit and two-layer (64 → 32) sigmoid networks, each trained and tested the same way

## Results
| Model | Train acc. | Test acc. | Test loss |
|---|---|---|---|
| Baseline | 98.5% | 94.7% | 0.120 |
| 64-unit sigmoid | 98.9% | 94.7% | **0.092** |
| 256-unit sigmoid | 98.5% | 94.7% | **0.089** |
| Two-layer (64 → 32) | **99.1%** | 94.7% | 0.103 |

**Takeaway:** every architecture reached the same **94.7% test accuracy**. Extra capacity improved *training* fit, and the deepest model also had a worse test loss, which is the start of overfitting. On a small, clean tabular dataset, a modest network is the right call.

**Skills:** Keras · class weighting · stratified evaluation · data-leakage prevention · overfitting diagnosis

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
