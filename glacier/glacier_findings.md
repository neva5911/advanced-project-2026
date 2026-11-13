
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
| Gradient Boosting | 1.014 | **1.507** |

### Key Findings
- Random Forest achieved the lowest MAE.
- Hour (37.6%) and sensor depth (34.4%) were the strongest predictors.
- Prediction errors were highest during pre-monsoon (MAE 1.220°C).
- Surface sensors (0 cm) had higher errors (MAE 2.102°C) than deeper sensors.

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
- The small dataset limits model reliability, especially for extreme ablation rates.

## 4. Conclusions and Limitations
- Nonlinear models substantially improved temperature prediction.
- Synthetic data did not meaningfully improve ablation prediction.
- Temporal dependence and limited seasonal coverage affect temperature evaluation.
- Only 22 real ablation observations are available.
- These models analyze glacier conditions, not direct disaster occurrence or risk.
