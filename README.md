# JPMorgan Chase Fraud Detection Optimization

## Project Overview

This project explores how JPMorgan Chase could use multi-objective optimization to improve its fraud detection strategies. The goal is to reduce estimated financial losses while maintaining a high approval rate for legitimate transactions.

## Business Problem

Banks need to prevent fraudulent transactions while making sure legitimate customers can complete their transactions without unnecessary delays or rejections. Increasing fraud detection can reduce losses, but it can also increase false positives and negatively affect customer experience.

## Objectives

- **Primary Objective:** Minimize estimated total financial losses.
- **Secondary Objective:** Maximize the legitimate transaction approval rate.

## Dataset

This project uses 100 synthetic scenarios generated for the optimization analysis. The dataset includes fraud detection sensitivity, manual review capacity, estimated fraud losses, review costs, and legitimate transaction approval rates.

The dataset is stored in `data/banking_fraud_scenarios.csv`. The prompt used to generate the dataset is also included in the data folder.

## Optimization Methods

The project uses Pareto frontier analysis to identify efficient scenarios and compare different strategies.

Five strategic approaches are evaluated:

1. Balanced strategy
2. Equity strategy
3. Loss priority strategy
4. Approval priority strategy
5. Custom weighted strategy

## Key Findings

The analysis identified 10 Pareto-efficient scenarios and 90 dominated scenarios. Increasing fraud detection sensitivity reduced estimated total losses but also lowered legitimate transaction approval rates.

The results demonstrate the tradeoff between fraud prevention, operating costs, and customer experience.

## Visualizations

The `images/` folder contains the exploratory charts and the final three-panel Pareto analysis visualization.

## Limitations

The dataset is synthetic and uses simplified assumptions. The results do not represent actual JPMorgan Chase transaction data or real fraud detection performance. Additional real-world data and variables would be needed for practical implementation.

## Project Files

- `optimization_engine.ipynb` - Main optimization notebook.
- `data/` - Synthetic dataset and generation prompt.
- `images/` - Exploratory and optimization visualizations.
- `requirements.txt` - Required Python libraries.