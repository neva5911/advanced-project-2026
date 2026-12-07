# Sindhupalchok Landslide Susceptibility

Study area: Sindhupalchok district, Nepal.
Data were extracted using Google Earth Engine and combined for this project.

## Files

| File | Rows | Content |
|---|---:|---|
| `data/Sindhupalchok_landslide_dataset.csv` | 2,452 | Grid points with soil, terrain, rainfall, land cover and landslide labels |
| `data/Sindhupalchok_landslides_inventory.csv` | 1,434 | Mapped landslides (2001–2016) matched to grid points |
| `data/processed/sindhupalchok_landslide_clean.csv` | 2,370 | Cleaned modelling table (created by notebook 01) |
| `data/processed/sindhupalchok_rf_predictions.csv` | 2,370 | Out-of-fold Random Forest susceptibility predictions (created by notebook 02) |

## Data sources & licences

The files in `data/` are derived from the following datasets. They were processed for this project
(unit conversions, sampling on a 1 km grid, and matching landslides to grid cells)
and are shared under the original licences.

| Data | Source | Licence |
|---|---|---|
| Landslide inventory | ICIMOD (2016). Landslide data of 14 earthquake affected districts of Nepal. https://doi.org/10.26066/RDS.31016 — Sindhupalchok subset, 4 date typos corrected | CC BY 4.0 |
| Soil properties | SoilGrids 2.0, ISRIC (Poggio et al., 2021) https://doi.org/10.5194/soil-7-217-2021 | CC BY 4.0 |
| Elevation / slope | NASADEM V001, NASA JPL (2020) https://doi.org/10.5067/MEaSUREs/NASADEM/NASADEM_HGT.001 | Public domain (US Gov) |
| Rainfall | CHIRPS v2.0, Funk et al. (2015) https://doi.org/10.1038/sdata.2015.66 | Public domain |
| Land cover | ESA WorldCover 10 m 2021 v200 (Zanaga et al., 2022) https://doi.org/10.5281/zenodo.7254221 — © ESA WorldCover project / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium | CC BY 4.0 |
| District boundary (used for sampling only) | geoBoundaries (Runfola et al., 2020) https://doi.org/10.1371/journal.pone.0231866 | CC BY 4.0 |

The data are provided "as is", without warranty. They may be redistributed but not sold.

## Full references

- Funk, C., Peterson, P., Landsfeld, M., Pedreros, D., Verdin, J., Shukla, S., Husak, G., Rowland, J., Harrison, L., Hoell, A., & Michaelsen, J. (2015). The climate hazards infrared precipitation with stations—a new environmental record for monitoring extremes. *Scientific Data*, 2, 150066. https://doi.org/10.1038/sdata.2015.66
- ICIMOD. (2016). Landslide data of 14 earthquake affected districts of Nepal [Data set]. ICIMOD. https://doi.org/10.26066/RDS.31016
- NASA JPL. (2020). NASADEM Merged DEM Global 1 arc second V001 [Data set]. NASA EOSDIS Land Processes DAAC. https://doi.org/10.5067/MEaSUREs/NASADEM/NASADEM_HGT.001
- Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E., & Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7, 217–240. https://doi.org/10.5194/soil-7-217-2021
- Runfola, D., Anderson, A., Baier, H., Crittenden, M., Dowker, E., Fuhrig, S., et al. (2020). geoBoundaries: A global database of political administrative boundaries. *PLoS ONE*, 15(4), e0231866. https://doi.org/10.1371/journal.pone.0231866
- Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F., & Arino, O. (2022). ESA WorldCover 10 m 2021 v200. https://doi.org/10.5281/zenodo.7254221

## Notes

- Figures that use land cover must carry the ESA WorldCover credit shown above.
- Verify the NASADEM DOI resolves before submission.
