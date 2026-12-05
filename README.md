# Breast Cancer Classification using Quantum Support Vector Classifier (QSVC)

## Overview
This practical implements a **Quantum Support Vector Classifier (QSVC)** using IBM's **Qiskit** and **Qiskit Machine Learning** libraries to classify breast cancer tumors (malignant vs. benign). Classical data is reduced to 2 dimensions using Principal Component Analysis (PCA) and mapped into a quantum Hilbert space using a 2-qubit `ZZFeatureMap`.

---

## Dataset & Preprocessing
* **Dataset:** Wisconsin Breast Cancer Diagnostic Dataset (loaded via `scikit-learn`).
* **Sample Split:** 40 training samples and 20 testing samples (stratified split).
* **Preprocessing Pipeline:**
  1. **Standardization (`StandardScaler`):** Normalized features to zero mean and unit variance.
  2. **Dimensionality Reduction (`PCA`):** Reduced 30 input features down to **2 principal components** (`feature_dim = 2`) to match the 2-qubit quantum circuit.
  3. **Scaling (`MinMaxScaler`):** Scaled features to the `[0, 1]` range for quantum angle encoding.

---

## Quantum Architecture
* **Feature Map:** `ZZFeatureMap` (`feature_dimension=2`, `reps=2`)
* **Quantum Kernel:** `FidelityQuantumKernel` (computes kernel matrix entries via quantum state fidelity)
* **Classifier:** `QSVC` (Quantum Support Vector Classifier)
* **Number of Qubits:** 2

---

## Results
Based on the test evaluation (`20` samples):
* **True Labels:** `[1 1 0 0 0 1 1 1 1 0 1 1 1 0 1 1 0 1 0 1]`
* **Predicted Labels:** `[1 1 0 0 0 1 1 1 1 0 1 1 1 0 1 1 1 1 0 0]`
* **Test Accuracy:** **90.0%** (18/20 correct predictions)

*(Note: A heatmap visualization of the `40x40` training quantum kernel matrix is also generated in the notebook.)*

---

## Prerequisites & Installation
To run this notebook locally or in Google Colab, install the required dependencies:

```bash
pip install qiskit qiskit-machine-learning scikit-learn matplotlib
```

---

## How to Run
1. Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook**.
2. Run all cells sequentially from top to bottom.
3. View the decomposed quantum circuit diagram, the training kernel matrix heatmap, and the final accuracy metrics.
