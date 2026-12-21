# Sindhupalchok Landslides — ML Findings

## 1. Objective

Identify which areas of Sindhupalchok district, Nepal, are more likely to have landslides, using machine learning. The analysis also tests whether SoilGrids soil properties improve prediction, or whether terrain and rainfall are already sufficient.

This is a **susceptibility** analysis. It shows **where** landslides are more likely, not **when** they will happen.

## 2. Dataset

| Item | Value |
|---|---|
| Grid points (original) | 2,452 |
| Grid points used after cleaning | 2,370 |
| Points with a landslide in their 1 km cell | 551 (23.2%) |
| Mapped landslides (ICIMOD inventory) | 1,434 |
| Landslides after the 2015 Gorkha earthquake | 85% |

Each point has terrain (NASADEM), rainfall (CHIRPS), land cover (ESA WorldCover), soil properties at 0–5 cm and 30–60 cm (SoilGrids) and a landslide label (ICIMOD). Data were extracted using Google Earth Engine and combined for this project. The full references are in the [project README](../README.md).

### Data Cleaning

- The data had no missing values or duplicates. The landslide counts in the grid file matched the inventory exactly.
- Five columns built from the landslide inventory were removed (landslide count, area, pre-/post-earthquake counts and distance to the nearest landslide). They contain the answer itself (**target leakage**). For example, distance to the nearest landslide alone almost perfectly separated the two classes.
- 82 "Snow and ice" points were removed. SoilGrids still gives soil values there, but they are not realistic, and none of these points had a landslide.
- Aspect was converted to sine and cosine. Annual rainfall was dropped because it was almost the same as monsoon rainfall (r ≈ 0.99).

## 3. Evaluation Method

Landslides happen in clusters, and nearby points have very similar values. A normal random train/test split would therefore give scores that are too optimistic. **Spatial cross-validation** was therefore used: the district was divided into about 5 km × 5 km blocks (120 blocks), and each model was always tested on blocks it had not seen during training.

Because only 23% of the points are landslides, ROC-AUC, PR-AUC and F1 were used instead of accuracy, and all models were trained with balanced class weights.

| Model | Random split ROC-AUC | Spatial CV ROC-AUC |
|---|---:|---:|
| Logistic Regression | 0.754 | 0.734 |
| Random Forest | 0.786 | 0.761 |
| Gradient Boosting | 0.781 | 0.752 |

The random split made every model look 0.02–0.03 better than it really was.

## 4. Model Results

| Model | ROC-AUC | PR-AUC | F1 |
|---|---:|---:|---:|
| Baseline | 0.500 | 0.232 | 0.000 |
| Logistic Regression | 0.734 | 0.449 | 0.484 |
| Random Forest | **0.761** | **0.469** | 0.493 |
| Gradient Boosting | 0.752 | 0.467 | **0.495** |

- All models were clearly better than the baseline.
- Random Forest was the best model overall (ROC-AUC 0.761).
- PR-AUC was about double the random level (0.47 compared with 0.23).

## 5. Does Soil Help?

The same Random Forest was trained on different groups of features:

| Features Used | ROC-AUC |
|---|---:|
| Terrain + rain + land cover | 0.740 |
| Soil only | 0.690 |
| Elevation only | 0.513 |
| Soil + elevation | 0.706 |
| **All features** | **0.761** |

| Model | ROC-AUC gain from adding soil | Folds improved |
|---|---:|---:|
| Random Forest | +0.021 | 5 of 5 |
| Logistic Regression | +0.008 | 4 of 5 |

### Key Findings

- Soil properties alone already give some useful information (0.690).
- In the EDA, soil values were strongly correlated with elevation (r ≈ 0.8), so the analysis checked whether soil was only repeating elevation. It is not: soil alone did much better than elevation alone (0.690 vs 0.513).
- Adding soil to terrain, rain and land cover improved the result by +0.021. This is small, but it was consistent: the Random Forest improved in all five spatial folds.

## 6. Most Important Features

Permutation importance was calculated on the spatial test folds:

| Rank | Feature | Group |
|---:|---|---|
| 1 | Elevation | Terrain |
| 2 | Mean slope (1 km) | Terrain |
| 3 | Max slope (1 km) | Terrain |
| 4 | Monsoon rainfall | Rain |
| 5 | Relief (1 km) | Terrain |
| 6 | Aspect | Terrain |

- Terrain was by far the most important group.
- The soil features together contributed about the same as rainfall.
- Land cover added almost nothing once terrain was included.

## 7. Where Are the High-Risk Areas?

The predicted probabilities were divided into five equal classes:

| Class | Landslide rate | Share of all landslide cells |
|---|---:|---:|
| Very low | 5.9% | 5.1% |
| Low | 10.3% | 8.9% |
| Moderate | 18.4% | 15.8% |
| High | 29.3% | 25.2% |
| Very high | **52.3%** | **45.0%** |

The "Very high" class covers only 20% of the points but contains 45% of the landslide cells.

**By elevation:**

| Elevation | Share of points in "Very high" |
|---|---:|
| Below 1,000 m | 6% |
| 1,000–1,500 m | 16% |
| 1,500–2,000 m | **37%** |
| 2,000–2,500 m | **32%** |
| 2,500–3,000 m | 19% |
| 3,000–4,000 m | 7% |
| Above 4,000 m | 0% |

- The highest risk is in the **steep middle hills between about 1,500 and 2,500 m**. "Very high" points have a median slope of about 33°, compared with about 29° for the whole district.
- The **high mountains in the north** (above 4,000 m) have the lowest risk. These areas are mostly rock, moss and bare ground.
- The **lowest valleys** (below 1,000 m) also have lower risk because they are flatter.

The susceptibility map is in `results/ml/02_susceptibility_map.png`.

## 8. Conclusions and Limitations

### Conclusions

- Machine learning gave a useful landslide susceptibility model for Sindhupalchok (spatial ROC-AUC 0.761).
- Slope, relief and elevation are the main factors, and monsoon rainfall adds a little.
- Soil properties give a small but consistent improvement, and they are not just a copy of elevation.
- Spatial cross-validation was important, because a random split overestimates performance.

### Limitations

- **No earthquake data:** 85% of the landslides came after the 2015 earthquake, but the dataset has no information on how strongly the ground shook (PGA).
- Geology and distance to rivers, roads and faults are not included.
- SoilGrids values are 250 m model estimates, so they do not show small local differences.
- The labels are for 1 km cells, so the model shows risky areas, not exact landslide locations.
- Most landslides come from one event (the 2015 earthquake), so the model may not work as well for landslides caused only by rainfall.

## 9. Next Steps

- Add earthquake shaking (PGA) from the USGS ShakeMap and check whether soil still helps.
- Try modelling landslides from before and after the earthquake separately.
- Add these results to the final Advanced Project report together with the glacier analysis.
