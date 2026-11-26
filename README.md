# Developer Burnout Classification Using Machine Learning

## Overview

This project focuses on analyzing and classifying developer burnout levels using supervised machine learning algorithms.

Developer burnout is a condition associated with prolonged work-related stress, excessive workloads, insufficient rest, and demanding development activities.

The project uses behavioral, productivity, and lifestyle-related features to classify developers into three burnout categories:

- Low
- Medium
- High

The main objective is to develop classification models, compare their predictive performance, and identify patterns associated with developer burnout.

## Research Objectives

- Analyze factors associated with developer burnout.
- Perform data cleaning and preprocessing.
- Explore relationships between developer characteristics and burnout levels.
- Implement multiple supervised machine learning algorithms.
- Compare model performance using test accuracy and cross-validation.
- Identify the best-performing classification model.

## Dataset

The dataset is obtained from Kaggle:

[Developer Burnout Prediction Dataset (7,000 Samples)](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples)

### Dataset Information

| Description | Value |
|---|---:|
| Initial observations | 7,000 |
| Initial features | 12 |
| Processed observations | 6,851 |
| Processed columns | 16 |
| Training data | 5,480 |
| Testing data | 1,371 |
| Target variable | burnout_level |
| Classification classes | 3 |

### Features

The dataset includes the following variables:

| Feature | Description |
|---|---|
| age | Developer's age |
| experience_years | Years of professional experience |
| daily_work_hours | Daily working hours |
| sleep_hours | Daily sleeping duration |
| caffeine_intake | Daily caffeine consumption |
| bugs_per_day | Number of bugs handled per day |
| commits_per_day | Number of daily code commits |
| meetings_per_day | Number of daily meetings |
| screen_time | Daily screen time |
| exercise_hours | Daily exercise duration |
| stress_level | Measured stress level |

Additional engineered features include:

- work_sleep_ratio
- active_hours
- bug_commit_ratio

The target variable is `burnout_level`, categorized into Low, Medium, and High.

## Methodology

The project follows these analytical stages:

### 1. Data Collection
- Load the developer burnout dataset.
- Inspect dataset dimensions, data types, and initial distributions.

### 2. Data Preprocessing
- Handle missing values.
- Perform data cleaning.
- Apply feature engineering.
- Encode categorical target variables.
- Normalize numerical features using MinMaxScaler.

### 3. Exploratory Data Analysis (EDA)
- Analyze feature distributions.
- Examine correlations between variables.
- Investigate patterns associated with burnout categories.
- Visualize relationships between productivity, lifestyle, and stress indicators.

### 4. Feature Engineering
Create additional variables to capture relationships between developer activities, including work-to-sleep ratio, active hours, and bug-to-commit ratio.

### 5. Model Development
Implement five supervised machine learning algorithms using an 80:20 train-test split.

### 6. Model Evaluation
Evaluate classification performance using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Stratified 5-Fold Cross-Validation

## Machine Learning Algorithms

Five classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting
5. K-Nearest Neighbors (KNN)

### Model Configurations

| Algorithm | Configuration |
|---|---|
| Logistic Regression | max_iter = 1000 |
| Decision Tree | max_depth = 8 |
| Random Forest | n_estimators = 150 |
| Gradient Boosting | n_estimators = 150 |
| KNN | n_neighbors = 7 |

## Model Performance

The following results were obtained from the notebook.

| Model | Test Accuracy | CV Accuracy |
|---|---:|---:|
| Logistic Regression | 93.87% | 93.65% |
| Decision Tree | 99.34% | 99.33% |
| Random Forest | 99.20% | 99.15% |
| Gradient Boosting | 99.71% | 99.45% |
| K-Nearest Neighbors | 81.04% | 81.70% |

### Best Performing Model

**Gradient Boosting Classifier**

- Test Accuracy: 99.71%
- Cross-Validation Accuracy: 99.45%
- Cross-Validation Standard Deviation: 0.15%

Gradient Boosting achieved the highest classification accuracy among the five evaluated algorithms.

## Repository Structure

```text
classification-analysis/
│
├── Classification_Analysis.ipynb
│
├── developer_burnout_dataset_7000.csv
│
├── burnout_cleaned.csv
│
├── burnout_scaled.csv
│
└── README.md
```

## Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/alsbbl/classification-analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd classification-analysis
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 4. Run the Notebook

Open the notebook using Jupyter Notebook:

```bash
jupyter notebook Classification_Analysis.ipynb
```

Alternatively, use Google Colab to run the notebook.

## Project Information

| Information | Details |
|---|---|
| Author | Safira Khoirulanisa Salsabila |
| Student ID | 2304010001 |
| Study Program | D3 Applied Statistics and Computing |
| Project | Developer Burnout Classification |
| Field | Data Science & Machine Learning |

## Conclusion

This project demonstrates the application of supervised machine learning for developer burnout classification.

Five classification algorithms were evaluated, with Gradient Boosting achieving the highest observed test accuracy of 99.71%.

The results demonstrate the classification capability of the evaluated models on the processed dataset. Further validation is necessary to assess generalization to independent developer populations.

---

**Keywords:** Machine Learning, Classification, Developer Burnout, Data Science, Random Forest, Gradient Boosting, Predictive Analytics.
