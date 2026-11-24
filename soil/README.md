# Sindhupalchok Landslide Susceptibility — Data Sources

Study area: Sindhupalchok district, Nepal.
Data were extracted using Google Earth Engine and combined by the author.

## Files

| File | Rows | Content |
|---|---:|---|
| `data/Sindhupalchok_landslide_dataset.csv` | 2,452 | Grid points with soil, terrain, rainfall, land cover and landslide labels |
| `data/Sindhupalchok_landslides_inventory.csv` | 1,434 | Mapped landslides (2001–2016) matched to grid points |
| `data/processed/sindhupalchok_landslide_clean.csv` | 2,370 | Cleaned modelling table (created by notebook 01) |

## Sources — `Sindhupalchok_landslide_dataset.csv`

| Variables | Source |
|---|---|
| Soil (clay, sand, silt, bulk density, coarse fragments, organic carbon, pH, texture) | Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen, B., Ribeiro, E., & Rossiter, D. (2021). SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty. *SOIL*, 7, 217–240. https://doi.org/10.5194/soil-7-217-2021 |
| Terrain (elevation, slope, relief, aspect) | NASA JPL. (2020). NASADEM Merged DEM Global 1 arc second V001 [Data set]. NASA EOSDIS Land Processes DAAC. https://doi.org/10.5067/MEaSUREs/NASADEM/NASADEM_HGT.001 |
| Rainfall (annual, monsoon, max daily) | Funk, C., Peterson, P., Landsfeld, M., Pedreros, D., Verdin, J., Shukla, S., Husak, G., Rowland, J., Harrison, L., Hoell, A., & Michaelsen, J. (2015). The climate hazards infrared precipitation with stations—a new environmental record for monitoring extremes. *Scientific Data*, 2, 150066. https://doi.org/10.1038/sdata.2015.66 |
| Land cover | Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W., Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M., Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.-E., Xu, P., Ramoino, F., & Arino, O. (2022). ESA WorldCover 10 m 2021 v200. https://doi.org/10.5281/zenodo.7254221 |
| District boundary | Runfola, D., Anderson, A., Baier, H., Crittenden, M., Dowker, E., Fuhrig, S., et al. (2020). geoBoundaries: A global database of political administrative boundaries. *PLoS ONE*, 15(4), e0231866. https://doi.org/10.1371/journal.pone.0231866 |
| Landslide labels | ICIMOD. (2016). Landslide data of 14 earthquake affected districts of Nepal [Data set]. ICIMOD. https://doi.org/10.26066/RDS.31016 |

## Sources — `Sindhupalchok_landslides_inventory.csv`

ICIMOD. (2016). Landslide data of 14 earthquake affected districts of Nepal [Data set]. ICIMOD. https://doi.org/10.26066/RDS.31016

## Attribution notes

- Maps or figures using the land cover layer must carry:
  *© ESA WorldCover project / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium.*
- Verify the NASADEM DOI resolves before submission.
