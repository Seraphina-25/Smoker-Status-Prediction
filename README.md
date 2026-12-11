# Smoker Status Prediction
This project investigates the application of Logistic Regression to predict smoking status using biological and health-related measurements from the [Download Dataset from Kaggle](https://www.kaggle.com/competitions/playground-series-s3e24/data).

## Overview

The objective of this project is to predict whether an individual is a smoker based on biological measurements collected during health screenings. This project compares a Dummy Classifier, Single-Feature Logistic Regression, and Multiple-Feature Logistic Regression to investigate whether combining multiple biological indicators improves prediction performance. The Multiple-Feature Logistic Regression model achieved the highest validation ROC-AUC of 0.8378 and a held-out test ROC-AUC of 0.8434, with a test accuracy of 75.81%.

## Summary of Workdone

### Data

The dataset consists of synthetic health screening observations provided through the [Binary Prediction of Smoker Status using Bio-Signals](https://www.kaggle.com/competitions/playground-series-s3e24/data)

- **Original labeled dataset:** 159,256.
- **Kaggle test dataset** 106,171.
- **Numerical features:** 18.
- **Categorical features:** 4.
- **Total predictor features:** 22.

Each observation contains measurements such as age, height, weight, blood pressure, hemoglobin, cholesterol, blood sugar, and liver enzyme levels.

The target variable is `smoking`:

- 0: Non-smoker
- 1: Smoker

### Target Distribution

| Smoking Status | Count | Percentage |
|---|---:|---:|
| Non-smoker | 89,603 | 56.26% |
| Smoker | 69,653 | 43.74% |
| Total | 159,256 | 100% |

### Dataset Splitting

The labeled dataset was divided using stratified sampling with a random seed of 72.

| Dataset | Proportion | Observations |
|---|---:|---:|
| Training | 70% | 111,479 |
| Validation | 15% | 23,888 |
| Testing | 15% | 23,889 |

Stratified sampling preserves the original class distribution across all three datasets.

The separate Kaggle test dataset does not contain smoking labels and is not used to calculate the reported test performance.

### Preprocessing / Clean up

No missing values were found in the training or Kaggle test datasets, and no duplicate observations or IDs were identified in the training dataset. Therefore, missing value imputation and duplicate removal were not required. The Interquartile Range (IQR) method was used to identify potential outliers. However, outliers were retained because extreme biological measurements may provide useful information. The log1p() transformation was applied to seven right-skewed numerical features: fasting blood sugar, triglyceride, LDL, serum creatinine, AST, ALT, and Gtp.

The ID column was removed because it does not provide meaningful biological information. One-hot encoding was applied to left hearing, right hearing, urine protein, and dental caries. Numerical features were standardized using StandardScaler to achieve zero mean and unit variance in the training data. A ColumnTransformer was used to combine numerical standardization and categorical encoding. To prevent data leakage, the transformer was fitted only on the training subset and then applied to the validation, held-out test, and Kaggle test datasets. After preprocessing, the number of predictor features increased from 22 to 30.

### Data Visualization

Exploratory data analysis was performed to understand the distribution of biological measurements and their relationships with smoking status.

### Smoking Status Distribution

![Smoking Status Distribution](figures/smoking_distribution.png)

The dataset contains slightly more non-smokers than smokers, with proportions of 56.26% and 43.74%, respectively.

### Hemoglobin Distribution

![Hemoglobin Distribution](figures/hemoglobin_distribution.png)

Hemoglobin distributions show differences between smokers and non-smokers, suggesting that hemoglobin may be useful for predicting smoking status.

### Individual Feature Discriminatory Ability

![Feature ROC-AUC](figures/feature_auc.png)

Individual numerical features were evaluated using adjusted ROC-AUC to measure their ability to distinguish between smokers and non-smokers regardless of the direction of their relationship with smoking status. The raw ROC-AUC was calculated using each numerical feature as a prediction score and smoking status as the true label.

The adjusted ROC-AUC was calculated as:

`Adjusted ROC-AUC = max(ROC-AUC, 1 - ROC-AUC)`

For example, HDL had a raw ROC-AUC of 0.3413, which was adjusted to 0.6587. This adjustment accounts for features that have an inverse relationship with smoking status and allows their discriminatory ability to be compared on the same scale.

| Feature | Adjusted ROC-AUC |
|---|---:|
| Hemoglobin | 0.7661 |
| Height | 0.7564 |
| Gtp | 0.7458 |
| Weight | 0.7116 |
| Triglyceride | 0.7030 |

Hemoglobin demonstrated the strongest individual discriminatory ability among the numerical features examined and was therefore selected for the Single-Feature Logistic Regression model.

### Problem Formulation

This project is formulated as a supervised binary classification problem. The input consists of 22 original biological and health-related predictor features, which increased to 30 after preprocessing. The output is the predicted probability that an observation belongs to the smoker class.

### Models

Three classification models were evaluated: Dummy Classifier, Single-Feature Logistic Regression, and Multiple-Feature Logistic Regression. The Dummy Classifier predicts the majority class and serves as a baseline for model comparison. The Single-Feature Logistic Regression model uses only standardized hemoglobin measurements to evaluate whether a single biological indicator can predict smoking status. The Multiple-Feature Logistic Regression model uses all 30 preprocessed predictor features to determine whether combining multiple biological and health-related measurements improves prediction performance.


### Training

The Dummy Classifier, Single-Feature Logistic Regression, and Multiple-Feature Logistic Regression took 0.0042, 0.0617, and 0.2125 seconds to train, respectively. Both Logistic Regression models used the LBFGS algorithm with a maximum of 1,000 iterations. Training stopped when the model converged or reached the maximum number of iterations. Loss curves were not recorded. Instead, training and validation ROC-AUC scores were compared to check for overfitting. The small differences between these scores suggest that the models did not significantly overfit. Differences in feature scales were handled using standardization, and categorical features were processed using one-hot encoding.

### Performance Comparison

ROC-AUC was selected as the primary performance metric because it measures how well a model distinguishes between smokers and non-smokers across different classification thresholds. 

### Validation Performance

| Model | Accuracy | Precision | Recall | F1-score | Balanced Accuracy | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Dummy Classifier | 0.5626 | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.5000 |
| Single-Feature Logistic Regression | 0.6911 | 0.6500 | 0.6363 | 0.6431 | 0.6850 | 0.7662 |
| Multiple-Feature Logistic Regression | 0.7525 | 0.7057 | 0.7444 | 0.7246 | 0.7516 | 0.8378 |


### Model Comparison

![Model Comparison](figures/model_comparison.png)

The Multiple-Feature Logistic Regression model achieved the highest performance across all validation metrics, with an accuracy of 75.25% and a ROC-AUC of 0.8378. Its validation ROC-AUC improved by 0.0716 compared to the Single-Feature Logistic Regression model. These results demonstrate that combining multiple biological and health-related features improves prediction performance compared to using hemoglobin alone.

### ROC Curves

![Validation ROC Curves](figures/validation_roc.png)

The ROC curves compare the ability of the three models to distinguish between smokers and non-smokers. The Multiple-Feature Logistic Regression model achieved the highest ROC-AUC, while the Dummy Classifier performed at the random baseline.

### Final Test Performance

The Multiple-Feature Logistic Regression model was selected based on its validation ROC-AUC and evaluated on the held-out test dataset containing 23,889 observations.

| Metric | Test Performance |
|---|---:|
| Accuracy | 0.7581 |
| Precision | 0.7114 |
| Recall | 0.7520 |
| F1-score | 0.7311 |
| Balanced Accuracy | 0.7574 |
| ROC-AUC | 0.8434 |

The final model achieved a test accuracy of 75.81% and a ROC-AUC of 0.8434. These results are consistent with the validation performance, suggesting that the model generalizes well to unseen data from the same dataset.

### Conclusions

The Multiple-Feature Logistic Regression model performed better than both the Single-Feature Logistic Regression and the Dummy Classifier. The results show that using multiple biological and health-related features improves smoking status prediction compared to using hemoglobin alone. The small difference between training and validation ROC-AUC scores suggests limited evidence of overfitting. Overall, Logistic Regression demonstrated that biological and health-related measurements can be useful for predicting smoking status.

### Future Work

Future work could explore other machine learning models, such as Random Forest, XGBoost, and Support Vector Machines, to determine whether they can improve prediction performance.

## How to reproduce results



| File or Directory | Description |
|---|---|
| Smoker_Status_Prediction.ipynb | Complete data analysis, preprocessing, model training, and performance evaluation |
| data/ | Local Kaggle dataset files |
| figures/ | Visualizations used in project documentation |
| requirements.txt | Required Python packages |
| README.md | Project documentation |
| .gitignore | Excludes datasets, virtual environments, and temporary files from version control |

The raw datasets are not included in the GitHub repository.

### Software Setup

#### Required Packages

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- JupyterLab

#### Installation

Clone this repository and navigate to the project directory.

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

### Data

Download the dataset from the following Kaggle competition:

[Binary Prediction of Smoker Status Using Bio-Signals](https://www.kaggle.com/competitions/playground-series-s3e24/data)

Create a directory named `data` inside the project folder.

Place the following files into the directory:

- train.csv
- test.csv
- sample_submission.csv

All required preprocessing steps are implemented in the Jupyter notebook.


## References

1. [Kaggle — Binary Prediction of Smoker Status Using Bio-Signals](https://www.kaggle.com/competitions/playground-series-s3e24)

2. [Scikit-learn — Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

3. [Scikit-learn — ROC-AUC Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html)

4. [Scikit-learn — StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)

5. [Scikit-learn — ColumnTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html)

   

