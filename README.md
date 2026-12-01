# CISC7204 Assignment 01 — Data Science Foundations in Practice

**HUANG ZIQI · MC641033 · University of Macau · CISC7204 Data Science and Data Visualization (Class B)**

Six modules of hands-on labs, each pairing a *guided lab* (worked example, self-paced) with an
*assessed lab* that had to be solved without a walkthrough. All work is Python + pandas +
scikit-learn in Jupyter.

## What is in here

| Module | Topic | Assessed work | Data |
|---|---|---|---|
| 01 | Data acquisition | Laptop pricing: read a header-less CSV, assign the 12 column names, clean `?` entries, check dtypes with `describe`/`info` | `laptops.csv` |
| 02 | Data wrangling | Missing values by mean, unit conversion (kg→lb, cm→in), binning price, one-hot encoding of `Screen` | `laptops.csv` |
| 03 | Exploratory data analysis | Regression and box plots per feature, grouped pivot of GPU × CPU cores, Pearson r with p-values | `laptops.csv` |
| 04 | Model development | Simple vs multiple linear regression, polynomials of degree 1/3/5, and a scaling + polynomial + regression pipeline, all compared on R² and MSE | `laptops.csv` |
| 05 | Model evaluation and refinement | Train/test splits, 4-fold cross-validation, order selection by R², ridge regression across alpha, `GridSearchCV` | `laptops.csv` |
| 06 | Final project | House price prediction: cleaning, waterfront box plots, `sqft_above` regression, multi-feature model, pipeline, ridge and second-order polynomial models | `housing.csv` |

Each module folder holds the notebook, its data, and a `screenshot/` (or `M0x/`) folder of the
step-by-step captures taken while solving the assessed labs.

## How to run

```bash
python -m venv .venv && .venv\Scripts\activate      # Windows
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open any `.ipynb` and run top to bottom; the CSVs sit next to the notebooks, so there are no
paths to fix.

## What I took from it

The labs are deliberately repetitive: the same `read → clean → describe → plot → model` loop,
six times, on two different datasets. That repetition is the point — by Module 06 the loop is
mechanical, and the only real decisions left are which features are worth keeping and whether a
model's R² is buying anything over a simpler one. The ridge and polynomial sections made the
trade-off concrete: extra flexibility improves the fit and damages the validation score.
