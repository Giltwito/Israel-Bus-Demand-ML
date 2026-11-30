# Predicting Bus Route Demand Levels and Identifying Operational Profiles in Israel

**Course:** Advanced Topics in Machine Learning, Ariel University (2026–2027)  
**Author:** Gil Twito  
**Status:** Project proposal / initial setup. Individual submission approval is pending.

> AI disclosure: This initial README was drafted with ChatGPT. Review it before publication. AI-assisted code will be marked in comments according to the course instructions.

## Dataset

- Publisher: Israeli Ministry of Transport, via [data.gov.il](https://data.gov.il/he/datasets/ministry_of_transport/ridership/7b126b6d-3411-4438-89c3-8eceea61c2db).
- Original file: `data/raw/ridership_2026.csv` (5,356 rows and 62 columns; Q1 2026).
- Unit of analysis: bus route-direction observations.
- Target: `AVGCommutersPerRide(Weekly)`; convert observed average ridership per trip to low, medium and high classes using thresholds estimated from training data only. The task is not a forecast of future demand.
- Candidate predictors: route geography, operator, service characteristics, vehicle characteristics, route length, number of stops, operating history, speed and service frequency. Exclude identifiers and passenger-derived predictors to prevent leakage. The final set will be validated during analysis.

## Planned methodology

**Classification:** Logistic Regression, Random Forest, SVM, CatBoost and MLP. Group observations by route ID for training and evaluation; fit preprocessing and tune hyperparameters on training data only. Compare Accuracy, Macro F1, Precision, Recall and confusion matrices.

**Clustering:** K-Means, Hierarchical Clustering and DBSCAN using suitably encoded and scaled route features, excluding the target and its derivatives. Evaluate cluster separation, noise coverage where relevant and interpretability.

**Experiments:** Compare operational-only and operational-plus-geographical features, investigate feature selection and PCA, tune hyperparameters, and analyze prediction errors and feature importance.

## Repository structure

```text
 data/raw/       Original dataset
 code/           Python scripts and notebooks (planned)
 figures/        Visualizations (planned)
 outputs/        Evaluation results (planned)
 docs/           Project reports (planned)
 requirements.txt  Initial planned dependencies
```

No final model performance is reported at this stage. The repository will be updated as experiments are implemented.

## Data attribution

The source dataset is attributed to the Ministry of Transport. See the government portal for applicable data-use terms. The project does not assign a new license to the source dataset.
