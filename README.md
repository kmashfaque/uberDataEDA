# Uber Data EDA: Trip Activity and Order Timing Analysis

A notebook-based exploratory data analysis project that examines Uber trip activity and masked order-transaction timing using Python, pandas, seaborn, and matplotlib.

---

## Overview

Operational teams need to understand **when demand occurs, how activity is distributed across categories, and how trip or transaction characteristics vary over time**. This project addresses that problem through exploratory data analysis of two independent datasets:

- A 2016 Uber trip dataset containing trip timestamps, categories, locations, mileage, and purpose.
- A masked 2021 order dataset containing customer, product, and transaction-timestamp fields.

The project cleans and enriches the trip data, profiles categorical and temporal patterns, explores mileage and correlations, and calculates order counts by hour of day. The analysis is descriptive and is implemented entirely in a Jupyter Notebook.

---

## Key Features

- Loads and inspects two CSV datasets with pandas.
- Handles missing trip purposes by filling them with the label `NOT`.
- Converts `START_DATE` and `END_DATE` to datetime values.
- Extracts trip date and hour from the start timestamp.
- Buckets trip start times into `Morning`, `Afternoon`, `Evening`, and `Night`.
- Removes missing values and duplicate records.
- Profiles categorical variables and their unique-value counts.
- Produces count plots for trip category, purpose, and time-of-day segment.
- Produces a correlation heatmap for numeric fields.
- Produces a monthly activity line chart.
- Plots the distribution of trips under 40 miles.
- Parses order transaction timestamps and computes purchase counts by hour of day.
- Includes one-hot encoding logic for `CATEGORY` and `PURPOSE`; the saved run of this cell ends in a `KeyError` rather than a completed transformation.

---

## Technology Stack

| Category | Technology |
|---|---|
| Language | Python 3.12.6 (recorded in notebook metadata) |
| Environment | Jupyter Notebook / IPython kernel |
| Data manipulation | pandas, NumPy |
| Visualization | matplotlib, seaborn |
| Preprocessing | scikit-learn `OneHotEncoder` |
| Data formats | CSV |
| Version control | Git / GitHub |

No requirements file, environment lockfile, database, or application framework is included in the repository.

---

## Project Architecture / Workflow

```mermaid
flowchart TD
    A[UberDataset.csv] --> B[Load into pandas DataFrame]
    B --> C[Clean data: fill missing PURPOSE, parse dates, drop missing and duplicate rows]
    C --> D[Feature engineering: date, hour, day-night segment]
    D --> E[Exploratory analysis: category, purpose, time segment]
    D --> F[Correlation heatmap of numeric fields]
    D --> G[Monthly activity line chart]
    D --> H[Trip mileage distribution under 40 miles]
    E --> I[Notebook visual outputs]
    F --> I
    G --> I
    H --> I
    J[Order_details-masked.csv] --> K[Parse Transaction Date]
    K --> L[Extract hour of day]
    L --> M[Count transactions by hour]
    M --> N[Printed hourly summary]
```

The two datasets are analyzed separately; the notebook does not join them.

---

## Data Analysis / Methodology

### Data Sources

| Dataset | Rows | Columns | Description |
|---|---:|---:|---|
| `UberDataset.csv` | 1,156 | 7 | Trip records with `START_DATE`, `END_DATE`, `CATEGORY`, `START`, `STOP`, `MILES`, and `PURPOSE` |
| `Order_details-masked.csv` | 581 | 4 | Masked order records with `Name`, `Email`, `Product`, and `Transaction Date` |

The notebook's initial inspection shows that `PURPOSE` is populated for 653 of 1,156 trip rows before imputation. The `Order_details-masked.csv` file uses masked customer names and email addresses.

### Data Preprocessing and Cleaning

1. Missing `PURPOSE` values are replaced with the literal label `NOT`.
2. `START_DATE` and `END_DATE` are converted to datetime using `errors="coerce"`.
3. Trip date and departure hour are extracted from `START_DATE`.
4. Start times are grouped into four segments using the boundaries `[0, 10, 15, 19, 24]`:
   - Morning
   - Afternoon
   - Evening
   - Night
5. Rows with missing values are removed.
6. Duplicate rows are removed.
7. The cleaned trip dataset contains **1,135 rows**, as reported by the notebook.

### Exploratory Analysis

- Frequency plots for `CATEGORY`, `PURPOSE`, and the derived `day-night` field.
- Unique-value counts for categorical and date fields.
- Correlation heatmap across numerical fields after attempting to exclude categorical columns.
- Monthly trip-count trend.
- Distribution of `MILES` restricted to trips below 40 miles.
- Hourly purchase counts after converting the order transaction timestamp.

### Statistical / Analytical Methods

The project uses **descriptive statistics and frequency analysis**: counts, unique-value inspection, time-based aggregation, correlation visualization, and distribution visualization. No hypothesis tests, forecasting models, machine learning models, or predictive evaluation metrics are implemented.

---

## Key Results and Insights

The following results are taken from saved notebook outputs or directly from the provided datasets.

### Trip Dataset

| Observation | Evidence |
|---|---|
| Raw trip records | 1,156 rows × 7 columns |
| Trip records after cleaning | 1,135 rows |
| Missing purposes before imputation | 503 rows; 653 non-null `PURPOSE` values |
| Distinct values after cleaning | 2 categories, 11 purposes, 175 start locations, 186 stop locations, 291 dates |
| Raw category distribution | 1,078 Business, 77 Personal, 1 missing |
| Mileage distribution view | Notebook plots only trips with `MILES < 40` |

Monthly ride counts printed by the notebook, in printed month order:

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 60 | 114 | 111 | 53 | 48 | 105 | 105 | 133 | 36 | 104 | 122 | 144 |

Observable pattern: December has the highest monthly count in the saved output (144), while September has the lowest (36).

### Order Dataset

The notebook processes **581 order records** and reports 23 hourly buckets (no transactions are reported for hour 4).

Top hourly transaction counts from the saved output:

| Hour | Transaction Count |
|---:|---:|
| 12:00 | 51 |
| 23:00 | 51 |
| 22:00 | 45 |
| 19:00 | 42 |
| 15:00 | 41 |
| 21:00 | 41 |

Observable pattern: transaction volume is highest at **12:00 and 23:00**, with 51 records in each of those hours.

The notebook labels this output as “Cumulative Number of Purchases,” but the values printed are per-hour counts and sum to 581.

No revenue, cost, operational savings, forecast accuracy, or business-impact figure is calculated in the repository.

---

## Project Structure

```text
uberDataEDA/
├── Untitled.ipynb                  # Main analysis notebook
├── UberDataset.csv                 # 2016 trip dataset
├── Order_details-masked.csv        # Masked order-transaction dataset
├── assets/                         # Plots extracted from saved notebook outputs
│   ├── category_distribution.png
│   ├── purpose_distribution.png
│   ├── time_of_day_distribution.png
│   ├── correlation_heatmap.png
│   ├── monthly_activity.png
│   └── miles_distribution.png
├── .ipynb_checkpoints/
│   └── Untitled-checkpoint.ipynb   # Notebook checkpoint
└── README.md
```

The `.git` directory is omitted from the tree above. The files in `assets/` were exported from the PNG outputs already saved inside `Untitled.ipynb`; the notebook itself was not changed.

---

## Installation and Setup

The repository does not include a `requirements.txt` file. Install the libraries imported by the notebook:

```bash
git clone https://github.com/kmashfaque/uberDataEDA.git
cd uberDataEDA

python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

The notebook metadata records Python 3.12.6, but no package versions are pinned.

---

## How to Run

1. Keep both CSV files in the same directory as `Untitled.ipynb`.
2. Start Jupyter Notebook from the repository directory:

```bash
jupyter notebook Untitled.ipynb
```

3. Run the notebook cells from top to bottom.

The saved notebook already contains executed outputs, so the results can be reviewed without re-running. The one-hot encoding cell is saved with a `KeyError`; re-running the notebook from a clean kernel may require resolving that cell before the full sequence completes without error.

---

## Screenshots / Visualizations

The plots below were exported from the PNG outputs saved inside `Untitled.ipynb`. They are stored in [`assets/`](assets/) for easy viewing.

### Trip Category and Purpose

| Category distribution | Purpose distribution |
|:---:|:---:|
| ![Trip category distribution](assets/category_distribution.png) | ![Trip purpose distribution](assets/purpose_distribution.png) |

### Time of Day and Correlations

| Time-of-day distribution | Numeric correlation heatmap |
|:---:|:---:|
| ![Trips by time-of-day segment](assets/time_of_day_distribution.png) | ![Correlation heatmap of numeric fields](assets/correlation_heatmap.png) |

### Monthly Activity and Mileage

| Monthly activity trend | Trip mileage distribution (`MILES < 40`) |
|:---:|:---:|
| ![Monthly activity trend](assets/monthly_activity.png) | ![Mileage distribution for trips under 40 miles](assets/miles_distribution.png) |

The notebook also includes a printed hourly purchase summary for the order dataset. No dedicated order-hour chart is present in the notebook.

---

## Limitations and Future Improvements

### Implemented Limitations

- The analysis is descriptive and does not include forecasting, segmentation, or predictive modeling.
- The two datasets are not joined because no verified shared key is present.
- The saved notebook contains a `KeyError` in the one-hot encoding cell, so the encoded dataset is not retained in the saved outputs.
- The order-hour output is labeled “Cumulative Number of Purchases,” although the printed values are hourly counts.
- Plot images in `assets/` are exported from saved notebook outputs; the notebook does not generate them through a separate reporting script.
- No dependency lockfile or automated test suite is provided.
- The notebook uses `sns.distplot`, which emits a deprecation warning in the saved output.
- The analysis is based on fixed local file paths (`UberDataset.csv` and `Order_details-masked.csv`).

### Proposed Improvements (Not Implemented)

- Add a reproducible `requirements.txt` or environment file with pinned versions.
- Fix and rerun the one-hot encoding step in a clean kernel.
- Generate chart assets automatically from a reusable analysis script.
- Add a dedicated order-hour visualization alongside the printed summary.
- Add reusable analysis functions or scripts instead of sequential notebook state.
- Add data-quality checks for missing values, date parsing, and duplicate records.
- Extend the analysis with demand patterns by day of week, route, or product where the data supports it.
- Add statistical testing or forecasting only if supported by a clear business question and validated data.

---

## Author

**K. M. Ashfaque Rahaman**

GitHub: [https://github.com/kmashfaque](https://github.com/kmashfaque)
