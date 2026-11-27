# Machine Learning Final Project – 2026

**Classification and Regression using Supervised Machine Learning**

## Overview

This repository contains the final project for the Machine Learning course (2026). The project explores two supervised machine learning tasks: classification and regression, using two different datasets.

The goal is to develop, train, and evaluate machine learning models while following a reproducible experimental workflow.

## Datasets

The project uses the following datasets provided as part of the assignment:

| Dataset | Task | Target Variable |
|---|---|---|
| `cheese_quality_dataset.xlsx` | Classification | `quality_grade` |
| `bonds_dataset.xlsx` | Regression | `bond_price` |

### 1. Cheese Quality Classification

A classification task that aims to predict the quality grade of cheese based on the available dataset features.

- **Dataset:** `cheese_quality_dataset.xlsx`
- **Target variable:** `quality_grade`
- **Problem type:** Classification

### 2. Bond Price Prediction

A regression task that aims to predict bond prices based on the available dataset features.

- **Dataset:** `bonds_dataset.xlsx`
- **Target variable:** `bond_price`
- **Problem type:** Regression

## Methodology

The project follows a consistent machine learning workflow:

1. Data loading and exploration.
2. Data preprocessing and preparation.
3. Training and testing data splitting.
4. Model training.
5. Model evaluation and performance comparison.

## Reproducibility

To ensure reproducible results, the project uses a fixed random seed:

```python
random_state = 42
```

The datasets are divided into training and testing subsets. The test set is reserved exclusively for final model evaluation to avoid data leakage.

## Project Structure

```text
machine-learning-classification-regression-2026/
│
├── data/
│   ├── cheese_quality_dataset.xlsx
│   └── bonds_dataset.xlsx
│
├── notebooks/
│   ├── cheese_classification.ipynb
│   └── bonds_regression.ipynb
│
├── README.md
└── requirements.txt
```

*The structure above is a suggested organization; adjust filenames to match the actual repository.*

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/machine-learning-classification-regression-2026.git
```

Navigate to the project directory:

```bash
cd machine-learning-classification-regression-2026
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Open the notebooks using Jupyter:

```bash
jupyter notebook
```

Run the classification and regression notebooks to reproduce the experiments.

## Author

Machine Learning Course – Final Project, 2026.
