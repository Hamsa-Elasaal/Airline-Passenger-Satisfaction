# Airline Passenger Satisfaction

![Airline Passenger Satisfaction](https://raw.githubusercontent.com/Hamsa-Elasaal/Airline-Passenger-Satisfaction/main/images/airline-banner.jpg)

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
