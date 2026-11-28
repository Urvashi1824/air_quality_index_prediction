# 🌍 Air Quality Index (AQI) Prediction Using Machine Learning

A Machine Learning-based project that predicts the Air Quality Index (AQI) of Indian cities using historical air quality data.

## 📌 Project Overview

This project uses regression algorithms to predict AQI values based on historical AQI records, previous AQI values, rolling averages, date-related features, and city information.

## 🎯 Objectives

- Analyze historical air quality data of Indian cities.
- Perform data preprocessing and feature engineering.
- Apply Machine Learning regression algorithms.
- Compare model performance using evaluation metrics.
- Select the best-performing model for AQI prediction.

## 📊 Dataset

- **Dataset:** Air Quality Index for Indian Cities 2015–2023
- **Original Records:** 299,974
- **Selected Cities:** 139
- **Final Records:** 182,918
- **Input Features:** 9
- **Target Variable:** Index Value (AQI)

**Dataset Source:** [Zenodo – Air Quality Index for Indian Cities 2015–2023](https://zenodo.org/records/11146316)

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## 🤖 Machine Learning Algorithms

1. Linear Regression
2. Random Forest Regressor

## 📈 Model Performance

| **Algorithm**     | **MAE** | **RMSE** | **R² Score** |
| ----------------- | ------: | -------: | -----------: |
| Linear Regression |   22.63 |    34.11 |       0.8025 |
| Random Forest     |   23.36 |    35.03 |       0.7916 |

Linear Regression achieved the best performance with an R² Score of **0.8025** and was selected as the final model.

## 🔍 Feature Importance

Lag_1 (previous day's AQI) was the most influential feature in the Random Forest model, contributing approximately **80.49%** of the total feature importance.

## 📁 Project Files

- air_quality_index_prediction.ipynb – Complete project implementation, data preprocessing, feature engineering, model training, and evaluation.
- `aqi_prediction_model.pkl` – Saved Linear Regression model with feature-column information.

## ▶️ How to Use

1. Download the project notebook.
2. Open it using Google Colab.
3. Upload the `India_AQI_Bulletins_Master.csv` dataset.
4. Run the notebook cells to reproduce the analysis and model training.

To load the saved model:

```python
import joblib

model_package = joblib.load('aqi_prediction_model.pkl')

model = model_package['model']
columns = model_package['columns']
features = model_package['features']
```

## ⚠️ Note

The model uses historical AQI values and date-related features to predict AQI. The evaluation uses a chronological 80:20 train-test split, with the test period covering December 28, 2022 to December 31, 2023.

The predictions are experimental and should not be treated as official air quality measurements or health advice.

## 👩‍💻 Project Information

Developed as a Machine Learning regression project using Python and Scikit-learn.
