# Po_valley_drought_forecasting
Probabilistic 1-month drought forecasting in the Po Valley (Northern Italy) using ERA5-Land climate reanalysis, SPEI-3, and Random Forest.

[![Python](https://shields.io)](https://python.org)
[![xarray](https://shields.io)](https://xarray.dev)
[![scikit-learn](https://shields.io)](https://scikit-learn.org)

## Research Objectives
The **Po Valley** (Northern Italy) is one of Europe's most critical agricultural and industrial basins, increasingly vulnerable to severe hydrological and agricultural droughts (such as the extreme summer 2022 crisis). 

This project develops a **1-month lead-time ($t+1$) probabilistic drought forecasting framework** using high-resolution gridded climate reanalysis data and machine learning. The model is trained exclusively on **physical hydrometeorological predictors** to estimate the probability of moderate-to-extreme drought conditions ($\text{SPEI-3} \le -1.0$) across the basin.
