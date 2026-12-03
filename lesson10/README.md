**Date**: Dec 4, 2026

**Tabular data**: exploring a table with many columns, choosing features and spotting leakage, PCA, decision trees, random forests, gradient boosting (XGBoost, LightGBM, CatBoost), and tabular foundation models that learn in context.

## Notebook

* [01_tabular.ipynb](01_tabular.ipynb): traffic accidents in Brno: will anyone be injured? From a raw table with 69 columns to gradient boosting and tabular foundation models (T4 GPU runtime)

## Data

[brno_accidents.csv.gz](brno_accidents.csv.gz): traffic accidents in Brno 2010–2023 recorded by the Police of the Czech Republic, from [data.brno.cz](https://data.brno.cz/datasets/298c37feb1064873abdccdc2a10b605f) (licence CC BY), downloaded on Dec 3, 2026. One row per participant of an accident (74,099 rows, 69 columns).

## Assignment 04 (due ⟨Dec 16, 8:00⟩)

Predict the asking price of Prague apartments.

* The training and test data are on Slack (`appartments_train.csv`, `appartments_test.csv`). In the test data the price is empty; the training apartments were chosen at random from the same sample.
* The metric is the [mean absolute percentage error (MAPE)](https://en.wikipedia.org/wiki/Mean_absolute_percentage_error).
* Submit a CSV with two columns, the apartment `id` and the predicted `price` (other columns are ignored), through the form: ⟨form link⟩.
* Any method is allowed: gradient boosting, a tabular foundation model, the advert text, an ensemble, a coding agent.

<details>
<summary>Columns</summary>

* `id`: unique identifier of the apartment
* `address`: address
* `layout`: layout of the apartment (e.g. “1+kk”, “2+1”, “3+kk”)
* `price`: price in CZK (the target)
* `gps_lat`, `gps_lon`: GPS coordinates
* `area`: floor area in m²
* `floor`, `total_floors`: floor, number of floors in the building
* `construction`: type of construction (e.g. brick, panel)
* `condition`: condition (e.g. new, after renovation)
* `ownership`: ownership (personal, cooperative)
* `cellar_area`, `balcony_area`, `garden_area`: area of the cellar, balcony, garden in m²
* `elevator`: elevator (“Yes”, “No” or empty)
* `parking`: number of parking spaces
* `poi_*_count`: number of doctors, leisure places, schools and kindergartens, public transport stops, grocery shops and restaurants nearby
* `poi_*_nearest`: distance to the nearest one of each (m)
* `text`: text of the advert
* `first_seen`, `last_seen`: date the advert was first and last seen

</details>

The data were scraped from [Sreality](https://www.sreality.cz) in 2025. If you want to scrape similar data yourself: all listings are at `https://www.sreality.cz/api/cs/v2/estates` (e.g. `?category_main_cb=1&category_type_cb=1&locality_region_id=10` = apartments, for sale, Prague), and the details of one listing at `https://www.sreality.cz/api/cs/v2/estates/<hash_id>`, where `hash_id` is the number at the end of the listing's URL.

## Links

* scikit-learn [user guide](https://scikit-learn.org/stable/user_guide.html)
* [XGBoost](https://xgboost.readthedocs.io), [LightGBM](https://lightgbm.readthedocs.io), [CatBoost](https://catboost.ai/docs)
* [TabArena](https://tabarena.ai): a living leaderboard of models for tabular data
