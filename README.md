# A Novel Approach to Breast Cancer Segmentation Using Attention-Enhanced U-Net and FedProx  

---

## Project Overview

This repository presents a novel framework for **breast cancer segmentation** that combines **federated learning** via the **FedProx algorithm** with a **U-Net architecture enhanced by attention mechanisms**. This approach effectively addresses the challenges posed by **non-IID distributed medical datasets** while preserving patient privacy. The framework achieves high segmentation accuracy on **Ultrasound Breast Cancer Imaging** datasets.

---

## Repository Structure

```
.
├── utils.py                # Utility functions for data handling and augmentation
├── preprocess.py           # Scripts for data preprocessing (normalization, resizing, etc.)
├── models.py               # U-Net implementation with attention mechanisms
├── federated_methods.py    # Implementation of the FedProx algorithm
├── train.py                # Model training in a federated setup
├── evaluate.py             # Model evaluation metrics (Dice Score, IoU, etc.)
├── requirements.txt        # List of required dependencies
```

---

## Results

Performance on the Ultrasound Breast Cancer Imaging dataset:

| Metric         | Score  |
|----------------|--------|
| Accuracy       | 96%    |
| Dice Score     | 0.93   |
| Intersection over Union (IoU) | 0.89   |

These results highlight the model’s capability to accurately segment tumor regions while ensuring privacy preservation.

---

## Prerequisites

- Python 3.8 or higher  
- TensorFlow/Keras (version 2.x or above)  

Install dependencies with:

```bash
pip install -r requirements.txt
```

---

## Usage

### Model Training and Data Preprocessing
Train the model in a federated setup using the `FedProx` method:
```bash
python train.py
```

### Evaluation
Evaluate the trained global model using `evaluate.py` to compute metrics such as **Dice Score**, **IoU**, and **Accuracy**:
```bash
python evaluate.py
```

---

## Dataset
- The dataset used in this study consists of **Ultrasound Breast Cancer Imaging Data**.

---

## Key Features

- **Federated Learning with FedProx**: Robust training on heterogeneous, non-IID datasets typical in medical imaging, enabling collaborative learning across institutions without data sharing.

- **Attention-Enhanced U-Net**: Improves focus on critical tumor regions for more precise segmentation, especially for irregular shapes.

- **Privacy Preservation**: Ensures sensitive patient data remains local to institutions, complying with privacy regulations.

---
