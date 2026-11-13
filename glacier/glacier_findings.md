
# Lirung Glacier — ML Findings

## 1. Objective

Analyze debris temperature and ablation measurements from Lirung Glacier, Nepal, using machine learning to identify environmental patterns relevant to glacier monitoring.

## 2. Temperature Dataset (4,357 Observations)

Five models were evaluated using a chronological train/test split within each season.

| Model | MAE (°C) | RMSE (°C) |
|---|---:|---:|
| Mean Baseline | 2.849 | 4.204 |
| Linear Regression | 2.252 | 3.605 |
| Ridge Regression | 2.271 | 3.603 |
| Random Forest | **0.913** | 1.525 |
| Gradient Boosting | 1.014 | 1.507 |
| Model Fusion (RF + GB) | 0.922 | **1.421** |

### Key Findings

- Random Forest achieved the lowest MAE (0.913°C).
- Model-level fusion achieved the lowest RMSE (1.421°C), improving RMSE by approximately 5.7% compared with Gradient Boosting.
- Hour (37.6%) and sensor depth (34.4%) were the strongest Random Forest predictors.
- Prediction errors were highest during pre-monsoon (MAE 1.220°C).
- Surface sensors (0 cm) had higher errors (MAE 2.102°C) than deeper sensors.

### Model-Level Fusion

Random Forest and Gradient Boosting predictions were combined using equal-weight averaging.

- Fusion reduced RMSE but did not improve MAE over Random Forest.
- The results suggest that combining models can reduce larger prediction errors.
- Further validation is needed to assess generalization.

## 3. Ablation Dataset (22 Observations)

Models were evaluated using Leave-One-Out Cross-Validation (LOOCV).

| Approach | MAE (cm/day) | RMSE (cm/day) |
|---|---:|---:|
| Mean Baseline | 1.205 | 1.669 |
| Linear Regression | 0.751 | 1.074 |
| Ridge Regression | 0.725 | 1.068 |
| Bootstrap Ridge | 0.729 | 1.076 |
| Interpolated Ridge | **0.724** | **1.061** |

### Key Findings

- Ridge Regression performed best among the original models.
- Bootstrap augmentation did not improve accuracy.
- Synthetic interpolation provided only a marginal improvement.
- The small dataset limits model reliability, particularly for extreme ablation rates.

## 4. Conclusions and Limitations

- Nonlinear models substantially improved temperature prediction.
- Model-level fusion improved temperature RMSE but not MAE.
- Synthetic augmentation did not meaningfully improve ablation prediction.
- Temporal dependence and limited seasonal coverage affect temperature evaluation.
- Only 22 real ablation observations are available.
- These models analyze glacier conditions, not direct disaster occurrence or risk.

## 5. Next Steps

- Begin SoilGrids extraction and EDA for mountainous Nepal.
- Investigate stronger model validation using independent measurement periods.
- Confirm whether model-level fusion matches the supervisor's intended scope.
- Incorporate findings into the final Advanced Project report.
