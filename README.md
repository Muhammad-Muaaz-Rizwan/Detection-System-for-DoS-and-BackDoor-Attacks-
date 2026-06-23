# AI-Based Network Intrusion Detection System

A machine learning project that detects network attacks by classifying traffic as **Normal**, **DoS**, or **Backdoor**, using the UNSW-NB15 dataset.

## Purpose

Cyber attacks are a major threat to networks. This project trains a model to automatically tell safe traffic apart from attack traffic, instead of relying on manual monitoring.

## Dataset

- **UNSW-NB15** — created by the University of New South Wales (UNSW), Australia
- Source: https://research.unsw.edu.au/projects/unsw-nb15-dataset
- ~93,000 rows used (training + testing files combined), filtered to 3 categories

## How It Works

1. Load and clean the training and testing data separately
2. Explore the data with visualizations (bar plots, histograms, box plots, heatmaps, etc.)
3. Encode text columns into numbers and scale features
4. Train 3 machine learning models on the training data
5. Test each model on unseen testing data and compare results

## Models Used

| Model | Test Accuracy |
|---|---|
| Random Forest | ~97% |
| Decision Tree | ~94% |
| Logistic Regression | ~78% |

**Random Forest** performed best and was selected as the final model.

## Key Features That Drive Detection

- `sttl` / `dttl` — Time-to-live values
- `sbytes` / `dbytes` — Bytes sent/received
- `rate` — Packet transmission rate

## Files

```
Detection System for DoS and BackDoor Attacks - Main notebook (all code)
UNSW_NB15_training-set.csv                    - Training data
UNSW_NB15_testing-set.csv                     - Testing data
README.md                                     - This file
```

## How to Run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload the notebook and both CSV files
3. Run all cells (**Runtime → Run All**)

## Requirements

```
pandas, numpy, matplotlib, seaborn, scikit-learn
```
