# Airline Passenger Satisfaction

![Airline Passenger Satisfaction](images/airline-banner.png)

A machine learning project focused on understanding airline passenger satisfaction and predicting customer experience using classification models.

## Project Overview

Passenger satisfaction plays an important role in the airline industry's success. Understanding what influences customer experience can help airlines identify service weaknesses and improve customer satisfaction.

This project analyzes passenger survey data and builds classification models to predict whether passengers are satisfied or neutral/dissatisfied.

## Key Results

Six machine learning models were compared using accuracy:

| Model | Accuracy |
|---|---:|
| K-Nearest Neighbors | 75.82% |
| Decision Tree | 94.08% |
| Logistic Regression | 82.07% |
| Random Forest | 86.31% |
| **Bagging** | **96.00%** |
| Naive Bayes | 86.31% |

**Best-performing model: Bagging**

Bagging achieved 96% accuracy, delivering the strongest overall classification performance among the six evaluated models.

## Evaluation Metric

Accuracy was selected as the primary metric for comparing the models because the target classes were relatively balanced:

- Training data: 56.7% neutral/dissatisfied and 43.3% satisfied.
- Testing data: 56.1% neutral/dissatisfied and 43.9% satisfied.

This makes accuracy a useful measure of overall classification performance without one class overwhelmingly dominating the results. Precision and recall remain valuable complementary metrics.

## Dataset

- **Source:** [Airline Passenger Satisfaction – Kaggle](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)
- **Total records:** 129,880
- **Training records:** 103,904
- **Testing records:** 25,976
- **Target variable:** Satisfaction

The dataset includes passenger demographics, travel information, service ratings, and flight delays.

## Method

The notebook works on the Kaggle train and test files separately, and every step is applied to both.

1. **Understand the data.** Shape, column types, descriptive statistics, the target balance (see above) and missing values.
2. **Clean.** Dropped the two index columns (`Unnamed: 0` and `id`). No duplicates and no inconsistent categories were found. The only missing values were in `Arrival Delay in Minutes` (310 rows in train, 83 in test), filled with the column median.
3. **Handle outliers.** Flight distance, departure delay and arrival delay had values far above the third quartile. Values outside 1.5 x IQR were replaced with the column median, and box plots before and after confirm the effect.
4. **Split.** `satisfaction` is the target (y), and all the other columns are the predictors (X), using the given train and test files.
5. **Models.** Six classifiers were fitted on the train set and scored on the test set, with accuracy as the main metric and a confusion matrix for each:
   - K-Nearest Neighbors: k was compared across values and checked with an error-rate curve, and k = 8 was chosen as the best.
   - Decision Tree: tuned with a grid search (`GridSearchCV`), with a depth-3 tree drawn to show the main splits.
   - Logistic Regression.
   - Random Forest (a small forest, max depth 3), with a feature-importance chart.
   - Bagging: 50 decision trees (minimum 8 samples per leaf) fitted on resampled data. This was the best model.
   - Gaussian Naive Bayes.

## How to run

1. Download `train.csv` and `test.csv` from the [Kaggle dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction) and put them in the same folder as the notebook (they are not in this repository).
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn scipy plotly pywaffle graphviz jupyter`.
3. Open `notebooks/Airline_Passenger_Satisfaction.ipynb` and run all cells. It was written in Google Colab, so skip the Google Drive mount cell if you run it locally.

## Tools & Technologies

- Python
- Pandas
- Scikit-learn
- Machine Learning
- Data Mining
- Data Visualization

## Project Report

The complete academic report documents the project methodology, analysis, model development, and findings.

[View the Final Academic Project Report](reports/Final_academic_project_report.pdf)

## Repository Structure

- `reports/` – Final academic project report.
- `notebooks/` – Jupyter Notebook containing the project analysis.
- `images/` – Project banner image.
- `README.md` – Project documentation.

## Project Team

- Hamsa Hani Samir
- Nouran Tarek Youssef
- Salma Saeed Fathi
