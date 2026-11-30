# Bus Route Demand in Israel

**Course:** Advanced Topics in Machine Learning — Ariel University (2026–2027)  
**Author:** Gil Twito  
**Status:** Project proposal / initial setup

This project investigates whether the level of bus route usage in Israel can be classified from operational and geographical characteristics. It also explores natural groups of routes using unsupervised learning. The goal is to identify patterns that may support public transport planning and service evaluation.

## Dataset

- **Source:** [Israeli government open data portal – Bus ridership](https://data.gov.il/he/datasets/ministry_of_transport/ridership/7b126b6d-3411-4438-89c3-8eceea61c2db)
- **Publisher:** Israeli Ministry of Transport
- **File:** [`ridership_2026.csv`](data/raw/ridership_2026.csv)
- **Period:** Q1 2026
- **Unit of observation:** A bus route and direction

### Data overview

| Property | Value |
| --- | ---: |
| Observations | 5,356 |
| Original columns | 62 |
| Distinct route IDs | 2,880 |
| Observations with a valid target | 5,351 |
| Missing target values | 5 |
| Exact duplicate rows | 0 |
| Candidate input features | 16 (15 original + 1 derived) |

The original CSV is stored unchanged. The table above describes the uploaded source file, before preprocessing.

## Classification target

The original variable, `AVGCommutersPerRide(Weekly)`, represents the average number of passengers per trip. To formulate a multiclass classification task, the continuous values will be divided into three relative usage levels.

| Class | Illustrative range (passengers per trip) | Observations |
| --- | --- | ---: |
| Low | ≤ 8.4 | 1,787 |
| Medium | > 8.4 and ≤ 18.3 | 1,795 |
| High | > 18.3 | 1,769 |
| **Total** | | **5,351** |

These descriptive thresholds and counts were calculated using the complete raw dataset. They are illustrative only: during modeling, thresholds will be estimated exclusively from the training partition (and within training folds when applicable). Observations with missing targets will be excluded from supervised training.

The project estimates relative observed ridership, not future demand or vehicle occupancy.

## Candidate input features

The following predictors describe the route, service and vehicle rather than observed passenger totals. Their availability, redundancy and contribution will be tested before final feature selection.

| # | Column / derived feature | Meaning | Type |
| ---: | --- | --- | --- |
| 1 | `AgencyName` | Bus operator | Categorical |
| 2 | `Metropolin` | Metropolitan area | Categorical |
| 3 | `OriginCityName` | Origin city | Categorical |
| 4 | `DestinationCityName` | Destination city | Categorical |
| 5 | `RouteType` | Route category | Categorical |
| 6 | `ServiceType` | Service category | Categorical |
| 7 | `RouteParticular` | Special route designation | Categorical |
| 8 | `BusType` | Bus type | Categorical |
| 9 | `BusSize` | Vehicle size category | Categorical |
| 10 | `NumOfAlternatives` | Number of route alternatives | Numeric |
| 11 | `RouteLength` | Route length | Numeric |
| 12 | `StationsInRoute` | Number of stops | Numeric |
| 13 | `OperationSince` | Operating history category | Categorical |
| 14 | `AverageSpeed` | Average speed | Numeric |
| 15 | `WeekyRides` | Weekly trip count | Numeric |
| 16 | `TuesdayRideShare` | Tuesday trips / weekly trips | Derived numeric |

`TuesdayRideShare` will be calculated from `DailyRides(Tuesday)` and `WeekyRides`. The spelling of `WeekyRides` is preserved from the original file. Feature definitions will be checked against the portal documentation as needed.

### Avoiding data leakage

Route identifiers, passenger totals, passenger counts by time period, passenger-derived cost indicators and demand-based recommendations will not be used as predictors. `RouteID` will be retained only for grouping observations during validation, so opposite directions of the same route cannot appear in both training and test sets. Preprocessing and model selection will be fitted on training data only. Operational features will be used as contemporaneous descriptors, not as guaranteed inputs for a future forecast.

## Methodology and experiments

### 1. Supervised learning

Five classifiers will be trained and compared:

| Model | Approach |
| --- | --- |
| Logistic Regression | Linear baseline classifier |
| Random Forest | Ensemble of decision trees |
| Support Vector Machine (SVM) | Margin-based classifier |
| CatBoost | Gradient boosting with categorical feature support |
| Multilayer Perceptron (MLP) | Feedforward neural network |

Evaluation will use Accuracy, Macro F1, class-level Precision and Recall, and confusion matrices. A simple majority-class baseline will provide a reference.

### 2. Unsupervised learning

| Model | Approach |
| --- | --- |
| K-Means | Centroid-based grouping |
| Hierarchical Clustering | Nested groups of similar routes |
| DBSCAN | Density-based grouping with noise detection |

Clustering will use suitably encoded and scaled features, without the target or its derivatives. We will compare cluster separation using Silhouette Score, report DBSCAN noise coverage, and interpret the operational profiles of the resulting clusters.

### 3. Additional experiments

- Explore missing values, distributions and correlations (EDA).
- Compare operational features alone against operational and geographical features together.
- Evaluate feature selection and dimensionality reduction (PCA).
- Tune model hyperparameters using grouped validation.
- Examine feature importance and classification errors.

All model training, optimization and final evaluation are planned work; no final performance is claimed here.

## Repository structure

```text
Israel-Bus-Demand-ML/
├── data/
│   └── raw/
│       └── ridership_2026.csv
├── code/                # Planned Python scripts and notebooks
├── figures/             # Planned charts and visualizations
├── outputs/             # Planned metrics and model results
├── docs/                # Planned project documentation
├── .gitignore
├── README.md
└── requirements.txt
```

## Setup

The project will be implemented in Python, primarily using Google Colab. The initial dependencies can be installed with:

```bash
pip install -r requirements.txt
```

The dependency list will be updated as implementation progresses.

## Generative AI disclosure

This README was drafted and revised with ChatGPT. AI-assisted code will be identified with comments, and AI-assisted text in submitted reports will be marked in red according to the course instructions.

## Data attribution

The original dataset is published by the Israeli Ministry of Transport through [data.gov.il](https://data.gov.il/). Consult the source page for applicable data-use terms. No new license is assigned to the original dataset by this repository.
