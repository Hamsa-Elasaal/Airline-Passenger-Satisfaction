# Airline Passenger Satisfaction

A machine learning project exploring airline passenger satisfaction and comparing classification models to identify the approach with the strongest predictive performance.

## Project Overview

Passenger satisfaction is shaped by several parts of the travel experience, from online services and boarding to the onboard experience. This project uses passenger survey data to explore satisfaction patterns and evaluate machine learning classifiers that predict whether a passenger is satisfied.

**Research question:** Which passenger and service-related factors are associated with satisfaction, and which classification model achieves the best predictive performance?

## Dataset

- **Source:** [Airline Passenger Satisfaction — Kaggle](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)
- **Observations:** 129,880 passenger records
- **Target variable:** `satisfaction`
- **Target classes:** `satisfied` and `neutral or dissatisfied`
- **Data coverage:** Passenger characteristics, travel details, service ratings, and flight-delay information.

The dataset is publicly available on Kaggle. The raw data files are not committed to this repository.

## Approach

The project follows a classification workflow:

1. **Exploratory data analysis** — inspect the dataset and understand passenger and satisfaction patterns.
2. **Feature engineering and preparation** — prepare the data for classification.
3. **Model development** — train and compare six classification models.
4. **Model evaluation** — compare predictive performance and identify the strongest-performing model.

The models include Bagging, Random Forest, and Decision Tree classifiers.

## Key Result

**Bagging achieved 96% accuracy**, the confirmed result reported for this project.

The analysis also highlighted **in-flight Wi-Fi** and **online boarding** among the strongest factors associated with passenger satisfaction.

> Accuracy is reported as the project's observed evaluation result. The README does not claim that this score is independently reproduced from files in the current repository.

## Tools & Technologies

- **Language:** Python
- **Data analysis:** pandas
- **Machine learning:** scikit-learn
- **Visualization:** Matplotlib, Seaborn

## Repository Contents

- `project-brief.pdf` — visual summary of the project.
- `README.md` — project overview, dataset source, approach, and main result.

## Reproducibility

To access the dataset, download the files from the [Kaggle dataset page](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction).

The current repository contains the project brief and this documentation; it does not currently include the analysis notebook or source code. Therefore, the full modelling workflow cannot be rerun from this repository alone.

## Author

**Hamsa Hani Elassal**  
[GitHub Profile](https://github.com/Hamsa-Elasaal)
