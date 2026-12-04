# VOIS-Water-Quality-Prediction
Machine Learning project for Water Quality Prediction and Analysis using Python and classification algorithms.
Water Quality Prediction and Analysis

Project Overview

This project uses Machine Learning techniques to predict water potability based on different water-quality parameters.

The goal is to analyze water-quality data, identify patterns, train classification models, and predict whether a water sample is classified as potable or non-potable.

Project: VOIS Water Quality Prediction and Analysis

Problem Statement

Access to safe drinking water is essential. Testing water quality involves analyzing several physical and chemical parameters. This project explores how Machine Learning can assist in classifying water samples based on these parameters.

Dataset

The dataset contains 3,276 water samples and the following nine input features:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

Target variable:

- 0 – Non-Potable
- 1 – Potable

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Machine Learning

Data Preprocessing

- Dataset exploration and statistical analysis
- Missing-value identification
- Median imputation
- Feature scaling for Logistic Regression
- Training and testing data split (80:20)

Machine Learning Algorithms

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

Model Evaluation

The models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

Model| Accuracy
Logistic Regression| 61%
Decision Tree| 60%
Random Forest| 66%

Random Forest achieved the highest accuracy among the three tested models. However, its recall for the potable class was 30%, showing that further improvement is needed.

Sample Prediction

An individual sample was tested using the Random Forest model.

- Predicted class: Non-Potable
- Non-Potable probability: 74%
- Potable probability: 26%

Project Files

- "VOIS_Water_Quality_Prediction.ipynb" – Complete project notebook
- "water_quality_model.pkl" – Trained Random Forest pipeline
- "model_comparison_results.csv" – Model evaluation results
- "feature_importance_results.csv" – Feature importance results

Limitations

- The model's predictions depend on the quality and distribution of the training dataset.
- The model does not replace laboratory water-quality testing.
- Further tuning and validation are required to improve potable-water detection.

Future Scope

- Improve model performance through hyperparameter tuning.
- Explore additional classification algorithms.
- Develop a user-friendly web application.
- Integrate real-time water-quality sensor data.

Disclaimer

This project is developed for educational and analytical purposes. A prediction of potable water does not guarantee that water is safe for drinking. Official laboratory testing is necessary to confirm drinking-water safety.
