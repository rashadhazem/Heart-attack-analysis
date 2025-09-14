# Heart Attack Prediction

A lightweight exploratory data analysis (EDA) and modeling starter for predicting heart disease using the provided `heart.csv` dataset. The main workflow lives in the Jupyter notebook `Heart Predicton.ipynb`.

## Overview
- **Goal**: Explore risk factors and build a baseline model to predict the presence of heart disease.
- **Data**: Tabular clinical features such as age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, ECG results, maximum heart rate, exercise-induced angina, ST depression (oldpeak), and ST slope.
- **Output**: Visual explorations and (optionally) baseline ML metrics produced within the notebook.

## Dataset
- File: `heart.csv`
- Example columns (from notebook inspection):
  - **Age**: Age in years
  - **Sex**: `M` or `F`
  - **ChestPainType**: e.g., `ATA`, `NAP`, `ASY`, etc.
  - **RestingBP**: Resting blood pressure
  - **Cholesterol**: Serum cholesterol
  - **FastingBS**: Fasting blood sugar (binary/indicator)
  - **RestingECG**: ECG results (e.g., `Normal`, `ST`, `LVH`)
  - **MaxHR**: Maximum heart rate achieved
  - **ExerciseAngina**: `Y` or `N`
  - **Oldpeak**: ST depression induced by exercise relative to rest
  - **ST_Slope**: Slope of the peak exercise ST segment
  - **HeartDisease**: Target label (0 = No, 1 = Yes)

Note: Column names match common public datasets (e.g., Kaggle "Heart Attack Analysis & Prediction"). If your file differs, update this README and the notebook accordingly.

## Project Structure
```
heart attack prediction/
├─ Heart Predicton.ipynb     # Main analysis notebook
├─ heart.csv                 # Dataset
└─ README.md                 # This file
```

## Getting Started
### 1) Prerequisites
- Python 3.8+
- Recommended: A virtual environment (venv or conda)

### 2) Install dependencies
Use pip to install the core libraries used in the notebook:
```bash
pip install pandas numpy scipy matplotlib seaborn plotly jupyter
```
If you plan to add modeling, you may also install scikit-learn:
```bash
pip install scikit-learn
```

### 3) Launch Jupyter and open the notebook
```bash
jupyter notebook
```
Then open `Heart Predicton.ipynb` and execute the cells top-to-bottom.

## Reproducibility Tips
1. Set a random seed before any model training to make results comparable.
2. Use train/validation/test splits or cross-validation to avoid data leakage.
3. Encode categorical variables consistently (e.g., One-Hot Encoding) before modeling.

## Suggested Baseline Modeling Steps (Optional)
1. Basic preprocessing: handle missing values, encode categoricals.
2. Train a simple classifier (e.g., Logistic Regression, Random Forest).
3. Evaluate with accuracy, precision/recall, F1, ROC-AUC.
4. Inspect feature importance (if supported) and calibration.

## Results
- Plots and metrics are produced inside the notebook. Export figures or metrics as needed.

## Notes
- Ensure the working directory contains `heart.csv` so `pd.read_csv('heart.csv')` resolves correctly.
- If you rename files or relocate data, update file paths in the notebook.

## Acknowledgments
- The dataset structure resembles the public "Heart Attack Analysis & Prediction Dataset" frequently shared on Kaggle. Please check and cite the original source if you distribute results.

