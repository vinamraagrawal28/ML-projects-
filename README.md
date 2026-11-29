# Hourly Energy Forecasting with ARIMA

An end-to-end time-series forecasting project using hourly Italian electricity load and solar-generation data from 2016. The project compares ARIMA forecasts with simple baselines and selects model parameters on a validation period before reporting a final test score.

> **Goal:** learn a careful forecasting workflow: inspect the time series, keep time order intact, establish baselines, tune without using the test set, and explain results with both metrics and plots.

This project is designed as a clear, reproducible learning project. It uses classical statistical time-series modelling; it is not a deep-learning model.

## Project question

Can historical hourly patterns help forecast later Italian electricity load and solar generation? The notebook models the two target series independently. Solar generation is not used as an input feature for the load model.

## Dataset

The project uses the 2016 hourly file `TimeSeries_TotalSolarGen_and_Load_IT_2016.csv`. The data has three columns:

| Column | Meaning | Unit |
| --- | --- | --- |
| `utc_timestamp` | Hourly timestamp in UTC | — |
| `IT_load_new` | Total electricity load in Italy | MW |
| `IT_solar_generation` | Actual solar electricity generation in Italy | MW |

The source documentation identifies the load and solar fields in megawatts (MW). The supplied year has 8,784 hourly timestamps because 2016 was a leap year; the load series contains missing observations, while the solar series has many zero nighttime readings. A solar value of `1` means 1 MW, not a binary label.

**Source:** [Open Power System Data — time series data](https://data.open-power-system-data.org/time_series/2017-07-09/), with original series attributed to ENTSO-E Transparency. Please retain this attribution and review the source terms if redistributing the dataset.

The CSV is kept in `data/`. If the dataset is not present after cloning, place the supplied CSV there using the exact filename above. The notebook also looks for the CSV beside itself, in the repository root, or in an `upload/` folder.

## Workflow

1. **Load and inspect:** parse UTC timestamps, sort observations, make the hourly frequency explicit, and check for missing rows and duplicate timestamps.
2. **Explore:** plot load and solar generation to see daily and seasonal patterns.
3. **Split by time:** use the first 60% for training, the next 20% for validation, and the final 20% for testing. No shuffling is used.
4. **Handle missing values:** forward-fill gaps only within the training segment used for fitting. Missing validation/test targets are excluded from metric calculations rather than treated as observed values.
5. **Create baselines:** compare a last-observation forecast and a daily seasonal-naive forecast that repeats the latest 24-hour pattern.
6. **Select ARIMA settings:** fit a small grid of `(p, d, q)` candidates and choose the order with the lowest validation RMSE. ADF and ACF/PACF are included as diagnostic aids, not automatic proof or parameter-selection rules.
7. **Final evaluation:** refit the selected order on training plus validation data, forecast the untouched test period, and compare it with the same baselines.
8. **Explain the outcome:** compare MAE and RMSE for each target, inspect forecast plots, and discuss limitations.

## Evaluation

- **MAE**: average absolute difference between forecast and observed values.
- **RMSE**: square root of average squared error; larger misses receive more weight.
- **Baseline comparison**: tells us whether ARIMA improves on simple forecasting rules.

Results are computed when the notebook is run; no performance numbers are hard-coded in this README. Scores should be compared within the same target and time period. MAPE is omitted because solar actuals include zeros, making percentage error undefined or misleading.

## Repository structure

```text
ML-projects-/
├── data/
│   ├── README.md
│   └── TimeSeries_TotalSolarGen_and_Load_IT_2016.csv
├── notebooks/
│   └── Hourly_Energy_Forecasting_ARIMA_Project.ipynb
├── requirements.txt
└── README.md
```

## Run the project

1. Clone the repository and open the project folder.
2. Create and activate a Python environment (recommended).
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter and open `notebooks/Hourly_Energy_Forecasting_ARIMA_Project.ipynb`.
5. Run the notebook from top to bottom. If needed, put the CSV in `data/` with its original filename.

## Limitations and next steps

- The dataset covers one year, so conclusions should not be generalized to every year or region.
- ARIMA uses each target's own history and does not include weather, holidays, or other external factors.
- Daily and weekly seasonality may call for a seasonal model such as SARIMA/SARIMAX.
- Solar forecasts from standard ARIMA may be negative even though physical generation cannot be; any clipping should be evaluated as a separate choice.
- The notebook forecasts the full validation/test blocks from the data available at each block's start. A future extension could use rolling-origin evaluation and shorter operational horizons.

Possible extensions include SARIMA/SARIMAX, calendar and weather features, rolling-origin backtesting, and a comparison with additional forecasting methods.
