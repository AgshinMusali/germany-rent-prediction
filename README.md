# Germany Rent Prediction

[Azərbaycan dilində oxu](README_az.md)

## 1. Goal
This project builds a model that estimates the **base rent (`baseRent`)** of an apartment in Germany before the listing is published. It gives a starting price to landlords who want to list an apartment and to people who research the rental market.

## 2. Dataset
Source: Kaggle, "Apartment rental offers in Germany" (ImmobilienScout24 listings). The dataset has 4 snapshots (Sep18, May19, Oct19, Feb20), 268,850 rows and 49 columns in total. The same apartment can appear in several snapshots.

## 3. Target: why `baseRent` and not `totalRent`
- `totalRent` includes heating and service charges, so it does not show the rent of the apartment itself.
- `totalRent` is 15.1% missing, while `baseRent` is 0% missing.
- Check: among rows where `totalRent` is filled, `totalRent = baseRent + serviceCharge` held exactly in only 68.4% of them. In most of the rest, the difference was `heatingCosts`.

## 4. Cleaning decisions
**Errors in the target (rows removed):**
- `baseRent` below 100 € or above 100,000 €: 217 rows
- rent above 100 € per m²: 10 rows (train 7, validation 3)

**Errors in features (value set to NaN, row kept):**
- living space of 5 m² or less
- more than 20 rooms
- floor number above 100
- construction year before 1500 or after 2021

**Missing values:** NaNs were filled with the median of the training set only (the same numbers were applied to validation and test). For `floor` and `yearConstructed`, an extra "was missing" flag column was added.

**Rule:** if the error is in the target, the row is removed (the model must not learn a wrong answer). If the error is in a feature, only that one cell becomes NaN and the row stays.

## 5. Data split
The data was split by group (train 70% / validation 15% / test 15%). Reason: the same apartment listing appears in several snapshots (20,463 rows in 9,206 groups). A random split would put the same apartment in both train and test, and the model would "see the exam questions in advance" (data leakage).
Group key: `geo_plz`, `street`, `livingSpace`, `noRooms`, `baseRent`, `floor`. All rows of one group go to the same part.
After cleaning: train 188,116 / validation 40,237 / test 40,270.
Checks: group overlap 0 / 0 / 0, and the `baseRent` median is within 5 € across the three parts.

## 6. Columns excluded from the model
The model estimates the price before the listing is published, so columns that are not known at that moment were removed:
- `totalRent`: contains `baseRent`, so it is close to the answer itself (leakage)
- `serviceCharge`, `heatingCosts`: set together with the listing, not known beforehand
- `baseRentRange`, `rent_m2`: derived from the target
- `scoutId`: an identifier, carries no information about the apartment

## 7. Model comparison
Models were tested from simple to complex. Each model was measured on the same validation set with MAE (mean absolute error, in euros). Because the number of columns changed between steps, the comparison shows only the general direction.

| Model | Validation MAE (€) |
| --- | --- |
| Global median | 311.2 |
| State + living-space bins | 172.4 |
| Linear regression (22 columns) | 239.1 |
| Log-linear regression | 218.2 |
| Random Forest (22 columns) | 152.2 |
| Random Forest (67 columns) | 113.0 |
| HistGradientBoosting (67 columns) | 95.6 |
| HistGradientBoosting + `krs_med` (mean of 3 seeds) | 91.0 |

Key findings:
- The simple binning baseline beat linear regression: a complex model is not automatically better.
- The biggest gains came from changing the model (Random Forest → HistGradientBoosting) and adding location information (district, postal code). Hyperparameter tuning gave only ~2 €.

Random Forest averages the predictions of many independent trees. HistGradientBoosting builds trees one after another, and each new tree corrects the errors of the previous ones. For this data, the second approach was more accurate.

## 8. Final result
Frozen configuration: HistGradientBoosting (learning_rate 0.1, max_iter 500), 68 columns.
Result (3 seeds, MAE in euros):
- Validation: 91.0 ± 0.7
- Test: 91.9 ± 0.9

The test set was opened only once, after all decisions were made. The test error is 0.9 € higher than validation. A likely explanation: all choices (columns, model) were made by looking at the validation set, so validation is slightly optimistic. The difference is also within the seed spread, so there is no evidence that it is a real difference.

## 9. Limitations
- **The dataset does not fully represent Germany:** it contains ImmobilienScout24 listings. The share of some states (e.g. NRW, Saxony) may differ from their share in the whole country.
- **The test set is not a fully new period:** train, validation and test come from the same 4 snapshots (2018–2020). The group split prevents the same apartment from appearing twice, but it does not show how the model would perform on a future market. A time-based split (Sep18–Oct19 train, Feb20 test) has not been tested yet.
- **The target may still contain errors:** 227 clearly wrong rows were removed, but the number of remaining errors is unknown.
- **Listing prices:** the data consists of rental listings scraped from Immoscout24, so baseRent is the asking price stated in the listing, not a confirmed signed rent.
- Snapshot dates: the Kaggle description mentions three scraping dates (Sep 2018, May 2019, Oct 2019), but the file contains four (additionally Feb 2020). The reason is not documented, so I rely on the data itself.
- ## 10. Repository structure
- `01_exploration.ipynb`: exploration and experiments (data checks, cleaning decisions, baselines, model comparison). Source of the numbers in sections 3, 4 and 7.
- `02_final_pipeline.ipynb`: clean pipeline from raw data to the final result (split, cleaning, features, HistGradientBoosting, 3-seed validation and test). Runs top to bottom. Source of the numbers in section 8.

The dataset (`immo_data.csv`, 274 MB) is not included. Download it from Kaggle ("Apartment rental offers in Germany") and place it in Google Drive at `/content/drive/MyDrive/immo_data.csv` to run the notebooks in Colab.
