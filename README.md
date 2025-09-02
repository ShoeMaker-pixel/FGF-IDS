## Federated Framework for Fine‑Grained Intrusion Detection

FGF-IDS is a research framework for intrusion detection.The project focuses on handling Non-IID data distributions and class imbalance, which are common in real-world network traffic.  

FGF-IDS integrates the following mechanisms:

\- **Loss-based Importance Sampling (LIS)**  

\- **FAT-NTD distillation + Feature Alignment (FA) composite loss**  

\- **Adaptive Gradient Balancing (AGB)**  

The goal is to achieve more robust and fine-grained attack detection performance on the UNSW-NB15 dataset.

## Requirement

This project was developed and tested under the following environment:

- Python 3.11.9
- TensorFlow 2.19.0  
- NumPy 1.26.4  
- Keras 3.9.0  
- Scikit-learn 1.6.1  
- pandas 2.2.2

## Dataset Preparation

UNSW-NB15 dataset, a real-world traffic dataset for intrusion detection problems. Publicly available at: https://research.unsw.edu.au/projects/unsw-nb15-dataset.

## Usage

To run the code, simply launch the Jupyter Notebook:

```
jupyter notebook FGF-IDS.ipynb
```

or, if you are using JupyterLab:

```
jupyter lab FGF-IDS.ipynb
```

This will open the notebook in your browser. You can then execute the cells sequentially (Shift + Enter) to reproduce the experiments.