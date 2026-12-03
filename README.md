# Po Valley Drought Forecasting
Probabilistic 1-month drought forecasting in the Po Valley (Northern Italy) using ERA5-Land climate reanalysis, SPEI-3, and Random Forest.

[![Python](https://shields.io)](https://python.org)
[![xarray](https://shields.io)](https://xarray.dev)
[![scikit-learn](https://shields.io)](https://scikit-learn.org)
[![Data](https://shields.io)](https://copernicus.eu)


## Research Objectives
The **Po Valley** (Northern Italy) is one of Europe's most critical agricultural and industrial basins, increasingly vulnerable to severe hydrological and agricultural droughts (such as the extreme summer 2022 crisis). 

This project develops a **1-month lead-time ($t+1$) probabilistic drought forecasting framework** using high-resolution gridded climate reanalysis data and machine learning. The model is trained exclusively on physical hydrometeorological predictors to estimate the probability of moderate-to-extreme drought conditions ($\text{SPEI-3} \le -1.0$) across the basin.

## Data & Methods
### 1. Data & AOI
* **Source:** [ERA5-Land Monthly Averaged Data](https://copernicus.eu) (Copernicus Climate Data Store, 1991–2025, $0.1^\circ \times 0.1^\circ$ spatial resolution).
* **Variables:**
  * `t2m`: 2-metre air temperature
  * `tp`: Total precipitation
  * `pev`: Potential evaporation
  * `swvl1`, `swvl2`, `swvl3`: Volumetric soil water across three root-zone depths (0–7 cm, 7–28 cm, 28–100 cm)
* **Domain:** Spatially clipped to the Po Valley study area, previously identified through the selection of the administrative boundaries of the provinces within the Po valley.

![Area of Interest](output_data/AOI.png)

### 2. Climatic Drought Index (SPEI-3)
* Computed the **3-month Standardized Precipitation Evapotranspiration Index (SPEI-3)** from the climatic water balance $D = P - |PET|$.
* Fitted a 3-parameter log-logistic distribution via Probability-Weighted Moments (PWM) separately for each calendar month, calibrated on the standard 30-year WMO climatological normal (1991–2020).
* **Operational Drought Definition:** $\text{SPEI-3} \le -1.0$ (Moderate to Extreme drought, representing **18.41%** of the dataset).

### 3. Feature Engineering & Anti-Leakage Design
* **Target Variable ($Y_{t+1}$):** Binary classification where $Y_{t+1} = 1$ if $\text{SPEI-3}_{t+1} \le -1.0$, and $0$ otherwise.
* **Predictors ($X_t$, 16 physical features):**
  * Current state ($t$): `t2m`, `tp`, `pev`, `swvl1`, `swvl2`, `swvl3`, `spei3`
  * 1-month lagged memory ($t-1$): `t2m_lag1`, `tp_lag1`, `pev_lag1`, `swvl1_lag1`, `swvl2_lag1`, `swvl3_lag1`, `spei3_lag1`
  * Cyclical seasonal encoding: $\sin(2\pi m/12)$ and $\cos(2\pi m/12)$
* **Chronological Split:** Trained on 1991–2020 (30 years) and evaluated out-of-sample on 2021–2025 (5 years) without random shuffling to eliminate temporal data leakage.

---

## Key Results & Physical Interpretation

### 1. Exploratory Climatological Trends (1991–2025)
Latitude-weighted spatial aggregation over the Po Valley reveals a consistent warming trend of **+0.486 °C/decade**, intensifying atmospheric evaporative demand during precipitation deficits.

![Mean Annual Temperature](output_data/mean_annual_temperature_2m.png)

### 2. Model Performance & Feature Importance (Test Set: 2021–2025)
* **ROC-AUC:** 0.873 (strong discrimination between drought and normal conditions 1 month ahead).
* **Overall Accuracy:** 84% at the default decision threshold ($p = 0.50$), with **0.66 precision** and **0.52 recall** for the minority drought class.

| Normalized Confusion Matrix | Random Forest Feature Importance |
| :---: | :---: |
| ![Confusion Matrix](output_data/confusion_matrix.png) | ![Feature Importance](output_data/feature_importance.png) |

* **Physical Insights:**
  * **Water Balance Memory (~64% importance):** Current `spei3` (**28.2%**), current precipitation `tp` (**17.4%**), lagged precipitation `tp_lag1` (**11.2%**), and lagged `spei3_lag1` (**7.7%**) dominate predictive skill, showing that the model autonomously reconstructs the physical memory of the 3-month rolling window.
  * **Thermal & Evaporative Stress (~16% importance):** `t2m` and `pev` capture heat-driven evapotranspiration anomalies.
  * **Soil Moisture Collinearity (~13% importance):** Soil water layers (`swvl1–3`) exhibit lower marginal Gini importance due to strong physical collinearity with antecedent precipitation and SPEI-3.

### 3. Spatial Case Study: Peak of the Summer 2022 Po Valley Drought
To evaluate spatial realism on an extreme event, the model was applied at the end of **June 2022** to forecast drought probability for **July 2022**. Despite receiving zero geographic coordinates as input, the model accurately reproduces the spatial severity gradient—assigning **>85% drought probability** across Piedmont, Lombardy, and western Emilia (where observed July 2022 SPEI-3 fell below $-2.0$) while correctly predicting lower risk along the eastern Alpine foothills.

![July 2022 Case Study](output_data/drought_forecast_vs_observed_2022_07.png)

## Limitations & Future Work
* **Decision Threshold Tuning:** With the default threshold ($p = 0.50$), the model achieves high precision (0.66) but moderate drought recall (0.52) due to class imbalance (~18% drought months). Lowering the probability threshold (e.g., to $p = 0.35$) would reduce missed drought alarms for agricultural early-warning applications.
* **Longer SPEI Timescales & Lead Times:** Extending the framework from agricultural drought (SPEI-3) to hydrological drought (SPEI-6 and SPEI-12) and testing 2- to 3-month forecast lead times ($t+2, t+3$).
* **Adding Static Physiographic Predictors:** Incorporating physical terrain features such as elevation (DEM) or soil texture/land cover instead of raw coordinates (`lat`/`lon`) to better capture Alpine vs. alluvial plain differences without spatial overfitting.
* **Model Benchmarking:** Comparing the Random Forest against simpler baselines (e.g., Logistic Regression or persistence forecasts) and gradient boosting algorithms (e.g., XGBoost / LightGBM).

  ---

## 📚 References
* Montanari, A., Nguyen, H., Rubinetti, S., Ceola, S., Galelli, S., Rubino, A., & Zanchettin, D. (2023). Why the 2022 Po River drought is the worst in the past two centuries. *Science Advances*, 9(32), eadg8304. [https://doi.org](https://doi.org)
* Muñoz-Sabater, J., Dutra, E., Agustí-Panareda, A., Albergel, C., Arduini, G., Balsamo, G., ... & Thépaut, J. N. (2021). ERA5-Land: A state-of-the-art global reanalysis dataset for land applications. *Earth System Science Data*, 13(9), 4349–4383. [https://doi.org](https://doi.org)
* Vicente-Serrano, S. M., Beguería, S., & López-Moreno, J. I. (2010). A multiscalar drought index sensitive to global warming: The Standardized Precipitation Evapotranspiration Index. *Journal of Climate*, 23(7), 1696–1718. [https://doi.org](https://doi.org)
