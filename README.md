# Did congestion pricing push New Yorkers onto Citi Bikes?

**ECO 3630 – Data Science for Economics and Finance, Final EDA Project (Fall 2026)**
Team: Mukesh, Kushaal

## Question
On January 5, 2025, New York started charging a toll to drive into Manhattan south of 60th Street.
We ask whether Citi Bike trips starting or ending inside that zone grew faster than trips elsewhere,
comparing January 5 – June 30, 2025 with the same dates in 2024 and controlling for weather and season.
A short second part asks who the system serves: how station coverage and use vary with neighborhood income.

## Data
| Data | Source |
| --- | --- |
| Citi Bike trips, Jan 2024 – Jun 2025 (64.4 million trips) | [Citi Bike System Data](https://citibikenyc.com/system-data) |
| Congestion zone boundary | [MTA Central Business District Geofence](https://data.ny.gov/d/srxy-5nxn), data.ny.gov |
| Daily weather, Central Park (USW00094728) | [NOAA NCEI daily summaries](https://www.ncei.noaa.gov/access/services/data/v1?dataset=daily-summaries&stations=USW00094728&startDate=2024-01-01&endDate=2025-06-30&dataTypes=PRCP,SNOW,TMAX,TMIN&units=standard&format=csv) |
| 2020 census tract boundaries, NYC | [NYC Open Data](https://data.cityofnewyork.us/d/63ge-mke6) |
| Median household income by tract (ACS 2020–2024, table B19013) | [Census Bureau ACS summary file](https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/) |

The raw trip files are 0.4–1 GB per month, so they are **not** in this repository.
`01_build_trip_panel.ipynb` downloads them and shrinks each month to daily trip counts per station, which are in `data/`.
The daily files are gzip-compressed (`.csv.gz`); `pd.read_csv` reads them directly.

## How to run
Open the notebooks in Google Colab and run them in order:
1. `01_build_trip_panel.ipynb` – downloads 18 months of trips, cleans them, and saves daily counts by start station and by end station, the station table and the row counts (about 1–1.5 hours the first time).
2. `02_zone_and_splits.ipynb` – tags stations inside/outside the zone, builds the panel, summary statistics, and compares growth inside vs outside the zone for trips starting and ending there.
3. `03_weather_and_regression.ipynb` – adds daily weather, draws trips over time and the main chart, and runs the regression.
4. `04_equity.ipynb` – matches stations to census tracts and compares coverage and use by neighborhood income.

The notebooks save to and read from a Google Drive folder (`MyDrive/eco3630_citibike/data`). To run them from this repository instead, change `data_dir` at the top to `"data"` and read the `.csv.gz` files.

Packages are listed in `requirements.txt`.

## Files
**Notebooks:** `01_build_trip_panel.ipynb`, `02_zone_and_splits.ipynb`, `03_weather_and_regression.ipynb`, `04_equity.ipynb`

**Charts**
- `fig_station_map.png` – stations inside and outside the congestion zone
- `fig_trips_hist.png` – daily trips per station, inside vs outside the zone
- `fig_did_splits.png` – extra trip growth inside the zone, by group, for trips starting and ending there
- `fig_daily_trips.png` – Citi Bike trips per day, Jan 2024 – Jun 2025
- `fig_weather.png` – daily trips vs temperature, dry and rainy days
- `fig_main_chart.png` – share of trips in the zone, 2025 vs the same months of 2024
- `fig_equity.png` – station use vs neighborhood income

**Data (`data/`)**
- `daily_YYYYMM.csv.gz` – trips per start station per day, by bike type and rider type (18 files)
- `end_daily_YYYYMM.csv.gz` – the same by end station (18 files)
- `station_table.csv` – one row per station: location, months active, zone flag
- `row_log.csv` – rows removed in each cleaning step, by month
- `did_splits.csv`, `did_splits_end.csv` – growth inside vs outside the zone, by group
- `zone_totals_start.csv`, `zone_totals_end.csv` – total trips per day inside and outside the zone
- `weather.csv` – daily weather, Central Park
- `regression_results.csv` – toll effect from the regression
- `equity_by_income.csv` – station coverage and use by neighborhood income group

**Report and slides:** `report.pdf`, `slides.pdf`
