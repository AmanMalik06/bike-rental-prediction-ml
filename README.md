# Bike Rental Demand Prediction

Forecasting hourly bike rental demand from weather and calendar features, using the Kaggle **Bike Sharing Demand** dataset (Capital Bikeshare, Washington D.C.). The notebook compares a Linear Regression baseline with a Decision Tree regressor.

## Dataset

Source: [Kaggle – Bike Sharing Demand](https://www.kaggle.com/c/bike-sharing-demand/data) (you need a Kaggle account to download it).

| File | Rows | Description |
| --- | --- | --- |
| `train.csv` | 10,886 | Two years of hourly records with the target `count` (total rentals), plus `casual` and `registered` |
| `test.csv` | 6,493 | Hourly records with the same features but no `count`, used to generate predictions |

Features: `datetime`, `season`, `holiday`, `workingday`, `weather`, `temp`, `atemp`, `humidity`, `windspeed`.

`train.csv` and `test.csv` are not included in this repository. Download them from the Kaggle page above and place them in the repository root before running the notebook.

`bike_sharing_data.csv` in this repository is a separate daily-level dataset. The notebook does not use it.

## Repository contents

- `BikeRentalPredictions.ipynb` – full analysis, modelling and prediction export
- `bike_sharing_data.csv` – separate daily dataset, not used by the notebook

## How to run

1. Download `train.csv` and `test.csv` from Kaggle and put them next to the notebook.
2. Install the dependencies: `pip install numpy pandas matplotlib seaborn scikit-learn jupyter`
3. Open `BikeRentalPredictions.ipynb` and run all cells.
4. The last cell writes the test-set predictions to `sample submission.csv`.

## Method

1. **Cleaning:** dropped `casual` and `registered` (they add up to the target) and parsed `datetime` into year, month, date, hour and day of the week.
2. **EDA:** examined demand by hour, month, season, weather and temperature.
3. **Feature selection:** dropped `atemp`, `windspeed`, `workingday`, `year`, the date column and the day of the week.
4. **Encoding:** one-hot encoded `season`, `weather`, `holiday`, `month` and `hour`.
5. **Target:** modelled `log(count)` to reduce skew.
6. **Train/validation split of `train.csv`:** 70% / 30% (`random_state=101`), giving 7,620 training rows and 3,266 validation rows.
7. **Models:** Linear Regression and a Decision Tree Regressor (`max_depth=5`).

## Results

| Model | Validation RMSLE |
| --- | --- |
| Linear Regression | 0.373 |
| Decision Tree (`max_depth=5`) | **0.226** |

The Decision Tree gave the lower validation error. RMSLE is computed in the notebook on the log-transformed target (`log(count)`).

### Key findings from the EDA

- Demand peaks at 8 AM and at 5–6 PM, which matches commuting hours.
- Demand is highest in June and lowest in January.
- Demand in light rain or snow is about 40% lower than on clear days.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook

## Author

Aman Malik
