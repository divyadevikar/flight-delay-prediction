# Flight Delay Prediction Using Machine Learning

## Project Overview

This project develops a Machine Learning classification system to predict whether a flight will be delayed or arrive on time.

Two classification algorithms, Logistic Regression and Random Forest, are implemented and evaluated using historical flight data.

## Project Objectives

- Clean and preprocess flight data.
- Handle missing values.
- Perform feature engineering.
- Encode categorical variables.
- Train classification models.
- Evaluate model performance.
- Save the best-performing model.

## Dataset

**Dataset:** Flight Delay Dataset  
**File:** Flight_Delay.csv

Important features include airline, flight date, scheduled arrival time, origin, destination, and distance.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

### 1. Data Preparation
- Examined missing values.
- Removed cancelled flights.
- Removed records with missing arrival delay.
- Converted Date into datetime format.

### 2. Feature Engineering
Created:
- Month
- Weekday

Selected relevant airline, route, schedule, and distance features.

### 3. Data Encoding
- Applied OneHotEncoder to categorical features.
- Applied StandardScaler to numerical features.

### 4. Model Building
Implemented:
- Logistic Regression
- Random Forest Classifier

Used an 80:20 train-test split with stratification.

### 5. Model Evaluation

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 97.31% | 62.80% |
| Precision | 97.31% | 97.81% |
| Recall | 100.00% | 63.18% |
| F1 Score | 98.64% | 76.77% |
| ROC-AUC | 0.5829 | 0.5855 |

Logistic Regression was selected based on its F1 score.

**Note:** The low ROC-AUC values indicate that further model investigation and improvement are required.

## Project Structure

```text
flight-delay-prediction/
│
├── dataset/
│   └── Flight_Delay.csv
│
├── models/
│   └── flight_delay_model.pkl
│
├── notebooks/
│   └── flight_delay_prediction.ipynb
│
├── outputs/
│   ├── model_comparison.csv
│   ├── roc_auc_scores.csv
│   ├── model_evaluation_report.txt
│   ├── logistic_regression_confusion_matrix.png
│   ├── random_forest_confusion_matrix.png
│   └── roc_curve.png
│
├── requirements.txt
└── README.md
```

## How to Run

### 1. Clone Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `flight_delay_prediction.ipynb` and execute the cells.

## Model Output

The trained model is saved as:

`models/flight_delay_model.pkl`

## Conclusion

This project demonstrates the use of supervised machine learning algorithms for flight delay classification.

It also demonstrates data preprocessing, feature engineering, model evaluation, and model serialization.

Further improvements are required before real-world deployment.

## Author

**Divya Devikar**