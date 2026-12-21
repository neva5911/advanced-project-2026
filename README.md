# Machine Learning-Based Analysis of Glacier Conditions and Landslide Susceptibility in Nepal

**Advanced Project in Computer Science (15 ECTS)** | MSc Computer Science, Roskilde University | Autumn 2026  
**Authors:** Neva Shrestha and Mana Karki 

## Overview

This project investigates the use of machine learning for environmental analysis in Nepal through two independent research tracks:

- **Glacier:** debris temperature and daily ice ablation prediction at Lirung Glacier, Langtang Valley.
- **Landslide:** spatial susceptibility assessment in Sindhupalchok District using terrain, rainfall, land cover and SoilGrids properties.

## Repository and notebook execution

| Track | Notebook (run in order) | Purpose |
|---|---|---|
| Glacier | [01 — Ablation EDA](glacier/notebooks/01_lirung_ablation_exploration.ipynb) | Data preparation and exploration |
| Glacier | [02 — Temperature EDA](glacier/notebooks/02_lirung_temperature_exploration.ipynb) | Data preparation and exploration |
| Glacier | [03 — Ablation ML](glacier/notebooks/03_lirung_ablation_ml.ipynb) | Regression and data augmentation |
| Glacier | [04 — Temperature ML](glacier/notebooks/04_lirung_temperature_ml.ipynb) | Regression and model fusion |
| Landslide | [01 — Landslide EDA](soil/notebooks/01_sindhupalchok_landslide_exploration.ipynb) | Preprocessing and spatial exploration |
| Landslide | [02 — Landslide ML](soil/notebooks/02_sindhupalchok_landslide_ml.ipynb) | Spatial validation, feature contribution and mapping |

Each track contains its own `data/`, `notebooks/` and `results/` directories. Both tracks can run independently using the supplied CSV files.

### Setup

```bash
git clone https://github.com/neva5911/advanced-project-2026.git
cd advanced-project-2026
conda create -n advanced-project python=3.12 -y
conda activate advanced-project
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the notebooks from their respective `notebooks/` directories so relative data paths resolve correctly. Run all cells in the order shown above. The original notebook metadata records Python 3.12.15 for the glacier track and 3.14.7 for the landslide track; dependency versions are not pinned.

## Key results

| Task | Validation | Main finding |
|---|---|---|
| Debris temperature (4,357 readings) | Chronological hold-out | Random Forest MAE: **0.913 °C**; RF–GB fusion RMSE: **1.421 °C** |
| Ablation (22 observations) | Leave-one-out cross-validation | Ridge Regression MAE: **0.725 cm/day** |
| Landslides (2,370 grid points) | Five-fold spatial block CV | Random Forest ROC-AUC: **0.761**, PR-AUC: **0.469** |

Including soil properties improved the mean Random Forest ROC-AUC by 0.021 across the five spatial folds. Synthetic augmentation did not meaningfully improve ablation prediction.

More: [Glacier findings](glacier/glacier_findings.md) · [Landslide findings](soil/soil_findings.md) · [Susceptibility map](soil/results/ml/02_susceptibility_map.png)

## Dataset sources and attribution

| Dataset | Source | Licence / terms |
|---|---|---|
| Lirung Glacier field measurements | [Chand & Kayastha (2021)](https://doi.org/10.5281/zenodo.4446387) | See source record |
| Landslide inventory | [ICIMOD (2016)](https://doi.org/10.26066/RDS.31016) | CC BY 4.0 |
| SoilGrids 2.0 | [Poggio et al. (2021)](https://doi.org/10.5194/soil-7-217-2021) | CC BY 4.0 |
| NASADEM | [NASA JPL (2020)](https://doi.org/10.5067/MEaSUREs/NASADEM/NASADEM_HGT.001) | Public domain |
| CHIRPS v2.0 | [Funk et al. (2015)](https://doi.org/10.1038/sdata.2015.66) | Public domain |
| ESA WorldCover 2021 | [Zanaga et al. (2022)](https://doi.org/10.5281/zenodo.7254221) | CC BY 4.0 |
| geoBoundaries | [Runfola et al. (2020)](https://doi.org/10.1371/journal.pone.0231866) | CC BY 4.0 |

Landslide data were processed by sampling environmental layers on a 1 km grid, converting units and matching inventory observations to cells. The inventory is a Sindhupalchok subset with four date typos corrected. © ESA WorldCover project / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium. Third-party datasets remain subject to their original terms.

## Limitations

The glacier analysis is constrained by limited field observations, particularly ablation measurements. The landslide model estimates relative spatial susceptibility from historical inventory records, rather than the timing or magnitude of future events. Neither track is an operational disaster early-warning system. Full methodology, findings and discussion are provided in the accompanying Advanced Project report.
