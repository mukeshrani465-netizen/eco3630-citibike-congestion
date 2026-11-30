# Did congestion pricing push New Yorkers onto Citi Bikes?

**ECO 3630 – Data Science for Economics and Finance, Final EDA Project (Fall 2026)**
Team: Mukesh, Kushaal

## Question
On January 5, 2025, New York started charging a toll to drive into Manhattan south of 60th Street.
We ask whether Citi Bike trips starting inside that zone grew faster than trips starting outside it,
comparing January 5 – June 30, 2025 with the same dates in 2024, and controlling for weather.

## Data
| Data | Source |
| --- | --- |
| Citi Bike trips, Jan 2024 – Jun 2025 | [Citi Bike System Data](https://citibikenyc.com/system-data) |
| Congestion zone boundary | [MTA Central Business District Geofence](https://data.ny.gov/d/srxy-5nxn), data.ny.gov |
| Daily weather, Central Park (USW00094728) | NOAA NCEI |

The raw trip files are 0.4–1 GB per month, so they are **not** in this repository.
`01_build_trip_panel.ipynb` downloads them and shrinks each month to station-day trip counts, which are in `data/`.
The daily files are gzip-compressed (`.csv.gz`); `pd.read_csv` reads them directly.

## How to run
1. Open the notebooks in Google Colab, in order.
2. `01_build_trip_panel.ipynb` – downloads 18 months of trips, cleans them, saves `data/daily_YYYYMM.csv`, `data/station_table.csv` and `data/row_log.csv` (about 1–1.5 hours), then saves compressed `.csv.gz` copies for this repository.
3. `02_zone_and_splits.ipynb` – tags stations inside/outside the zone, builds the panel, and compares growth by rider and bike type. Saves `data/did_splits.csv`, `fig_station_map.png` and `fig_did_splits.png`.

The notebooks save to and read from a Google Drive folder (`MyDrive/eco3630_citibike/data`). To run them from this repository instead, change `data_dir` at the top to `"data"` and read the `.csv.gz` files.
4. *(Kushaal's notebooks: weather merge, main chart, regression.)*

Packages are listed in `requirements.txt`.

## Files
- `01_build_trip_panel.ipynb` – data download and cleaning
- `02_zone_and_splits.ipynb` – zone tagging, station expansion check, splits
- `fig_station_map.png` – Citi Bike stations inside and outside the congestion zone
- `fig_did_splits.png` – extra trip growth inside the zone, by rider and bike type
- `data/daily_YYYYMM.csv.gz` – trips per station per day, by bike type and rider type (18 files)
- `data/station_table.csv` – one row per station: location, months active, zone flag
- `data/row_log.csv` – rows removed in each cleaning step, by month
- `data/did_splits.csv` – growth inside vs outside the zone, by group
- `report.pdf`, `slides.pdf` – final report and presentation
