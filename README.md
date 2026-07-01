# What are my Options: Comparing Modern Approaches to Derivatives Pricing

This repository contains the code and data for my Bachelor thesis, **"What are my Options: Comparing Modern Approaches to Derivatives Pricing."** The project explores and compares different methods for pricing financial derivatives — American and European call and put options — using both classical analytical models and modern machine learning approaches.

**TL;DR:** A feedforward neural network (MLP) consistently outperformed both classical models (Black-Scholes, Binomial) and other ML models (SVR, Random Forest, XGBoost, LightGBM) across every option type tested. For American call options, MLP cut RMSE to 0.52 versus 1.41 for the Binomial model and MAE to 0.33 versus 0.69 — roughly a 60-70% error reduction — while maintaining a near-perfect R² of 0.9999+. SVR was the weakest ML model throughout; XGBoost and LightGBM landed solidly in between.

---

## Table of Contents

- [Overview](#overview)
- [Files and Structure](#files-and-structure)
- [Usage](#usage)
- [Data Description](#data-description)
- [Results](#results)
- [Acknowledgments](#acknowledgments)

---

## Overview

The project combines traditional financial modeling (the binomial tree model) with modern machine learning approaches to price derivatives. The key objectives are:
- Implement and evaluate traditional pricing models (Black-Scholes, Binomial).
- Develop and tune machine learning models (SVR, Random Forest, XGBoost, LightGBM, MLP) for pricing options.
- Compare the results across methods and evaluate their predictive performance (RMSE, MAE, R²).

---

## Files and Structure

### Main Files

- **`What are my Options - Comparing Modern Approaches to Derivatives Pricing.pdf`** — the full bachelor thesis with financial theory, methodology, and detailed results.
- **`code/BinomialCalculations.ipynb`** — implements the binomial tree model for pricing American call and put options and compares theoretical vs. market prices.
- **`code/ModernEvaluations.py`** — trains and tunes the machine learning models (SVR, Random Forest, XGBoost, LightGBM, MLP) to predict option prices, and outputs performance metrics.
- **`data/DataCallAme.xlsx`, `data/DataPutAme.xlsx`** — American call/put option datasets.
- **`data/DataCallEuro.xlsx`, `data/DataPutEuro.xlsx`** — European call/put option datasets.

---

## Usage

### 1. Binomial Model
Open and run the notebook:

```bash
jupyter notebook code/BinomialCalculations.ipynb
```

This will:
- Load and clean the American options dataset.
- Compute theoretical call and put option prices via the binomial tree.
- Evaluate deviations between calculated and observed market prices.

### 2. Machine Learning Models
Run the evaluation script:

```bash
python code/ModernEvaluations.py
```

This will:
- Load the American and European option datasets.
- Train multiple machine learning models with hyperparameter tuning.
- Generate learning curves and save performance metrics (RMSE, MAE, R²) for each model/dataset combination.

---

## Data Description

Each dataset contains the following columns:

- **Volatility** — historical volatility of the underlying asset (3-year historical volatility).
- **Risk free rate** — annualized risk-free interest rate (treasury rate of the corresponding country).
- **Underlying Price** — current price of the underlying asset.
- **Strike Price** — strike price of the option.
- **In Years** — time to maturity, in years.
- **Settle C** — observed market price of the call option.
- **Settle P** — observed market price of the put option.

### Example Data Row

| Volatility | Risk free rate | Underlying Price | Strike Price | In Years | Settle C | Settle P |
|------------|----------------|-------------------|--------------|----------|----------|----------|
| 0.3739     | 0.03288        | 27.44             | 16           | 0.077    | 11.49    | 10.32    |

---

## Results

### Binomial Model
- Computed theoretical prices for American call and put options.
- Compared theoretical prices against observed market-settled prices.

### Machine Learning Models
- Evaluated RMSE, MAE, and R² for SVR, Random Forest, XGBoost, LightGBM, and MLP across all four datasets.
- **MLP was the best-performing model overall**, achieving the lowest RMSE/MAE and highest R² across both American and European, call and put options — see the thesis (Section 8-9) for full result tables.
- SVR consistently underperformed and showed signs of underfitting; XGBoost and LightGBM offered strong, competitive results but trailed MLP.

---

## Acknowledgments

The datasets and project structure were inspired by research into financial derivatives pricing models.

Special thanks to my thesis supervisor for guidance throughout the project.

---

### Questions or Suggestions?
Feel free to open an issue or submit a pull request if you have any questions or suggestions.‚