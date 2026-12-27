# -QSVM-vs-classical-SVM-for-DDoS-detection-on-CICDDoS2019-
Comparing Quantum SVM with classical SVM (Linear and RBF) for binary and multiclass DDoS attack detection on the CICDDoS2019 dataset. 
# QSVM vs SVM for DDoS Detection

This project compares a Quantum Support Vector Machine (QSVM) with classical
SVMs (Linear and RBF) on the CICDDoS2019 dataset.

## Tasks
- Binary classification
- Multiclass classification

## Evaluation
10 repeated runs, with a corrected resampled t-test (Nadeau-Bengio).

## Key findings
- QSVM significantly outperformed Linear SVM in both tasks (p < 0.001).
- No significant difference was found between QSVM and RBF SVM (p > 0.05).
- The linear baseline reached its iteration limit in some multiclass runs,
  so that gap should be read with caution.

## Dataset
[CICDDoS2019](https://www.unb.ca/cic/datasets/ddos-2019.html),
Canadian Institute for Cybersecurity.

All CSV files from the first day (12 January) were used (11 files).
A sample of flows was drawn from them for the experiments.
The data is not included in this repository.
