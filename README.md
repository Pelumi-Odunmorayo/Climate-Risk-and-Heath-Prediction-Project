# Climate-Risk-and-Heath-Prediction-Project
Machine learning project for predicting climate risk and health outcomes using weather and environmental data.
# Climate Risk and Health Prediction Project

Prediction of climate-sensitive mortality using machine learning. This project identifies which deaths are climate-sensitive (class 1) and which are non-climate-sensitive (class 0) to support health workers in Uganda.

## Group Members
- Odunmorayo Pelumi (Group 91)

## Project Overview
This project uses 3146 records from Uganda to predict climate-sensitive mortality. Climate factors like temperature, combined with demographics like age, gender, and zone, affect mortality risk. Young children under 5 are more vulnerable to diarrhoea, malaria, and flood-related diseases.

## Data & Methods
- Data cleaning: missing values, outliers, duplicate removal
- Encoding: zone and gender
- Train-test split with stratify
- SMOTE for class imbalance
- Feature scaling with StandardScaler

## Models Trained
- Logistic Regression
- Random Forest
- Decision Tree
- SVM

All models were trained on the same scaled and balanced training data and tested on the same original test data for fair comparison.

## Results
Logistic Regression performed best:
- Accuracy: 0.75
- Precision: 0.80
- Recall: 0.82
- F1-score: 0.81
- ROC AUC: 0.77

SVM was second with accuracy 0.73. Random Forest third, Decision Tree last due to overfitting.

Age was the most important feature (coefficient -1.01). As age increases, probability of climate-sensitive mortality decreases in this dataset.

The model misclassified 72 climate-sensitive cases, so it should support health workers, not replace them.

## Future Work
- Try XGBoost and hyperparameter tuning
- Add humidity and wind speed features
- Collect more recent data and test on a different district

## Files in this Repo
- Climate Risk and Health Prediction Capstone Grp 91.ipynb - Main notebook
- Climate Risk and Health Prediction Capstone Grp 91.html - HTML version
- Train.csv / Test.csv - Dataset
- data_dictionary.csv - Column descriptions
- Project Description.docx - Documentation

## View HTML Results
Open the .html file in this repo to view charts and results without running code.

## Submitted by
Odunmorayo Pelumi - Group 91
