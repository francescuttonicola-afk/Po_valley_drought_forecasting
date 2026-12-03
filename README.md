# Po_valley_drought_forecasting
Probabilistic 1-month drought forecasting in the Po Valley (Northern Italy) using ERA5-Land climate reanalysis, SPEI-3, and Random Forest.

[![Python](https://shields.io)](https://python.org)
[![xarray](https://shields.io)](https://xarray.dev)
[![scikit-learn](https://shields.io)](https://scikit-learn.org)

## Research Objectives
The **Po Valley** (Northern Italy) is one of Europe's most critical agricultural and industrial basins, increasingly vulnerable to severe hydrological and agricultural droughts (such as the extreme summer 2022 crisis). 

This project develops a **1-month lead-time ($t+1$) probabilistic drought forecasting framework** using high-resolution gridded climate reanalysis data and machine learning. The model is trained exclusively on **physical hydrometeorological predictors** to estimate the probability of moderate-to-extreme drought conditions ($\text{SPEI-3} \le -1.0$) across the basin.

![Area of Interest](output_data/AOI.png)

## Data & Methods
### Data & AOI
* **Source:** [ERA5-Land Monthly Averaged Data](https://copernicus.eu) (Copernicus Climate Data Store, 1991–2025, $0.1^\circ \times 0.1^\circ$ spatial resolution).
* **Variables:**
  * `t2m`: 2-metre air temperature (converted from K to °C)
  * `tp`: Total precipitation (converted from m/day to mm/day and mm/month)
  * `pev`: Potential evaporation (converted from m/day to mm/day and mm/month)
  * `swvl1`, `swvl2`, `swvl3`: Volumetric soil water across three root-zone depths (0–7 cm, 7–28 cm, 28–100 cm)
* **Domain:** Spatially clipped to the Po Valley administrative basin (`EPSG:4326`), yielding **330,268 valid pixel-month observations**.
