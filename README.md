<p align="center">
  <img src="assets/banner.svg" alt="Animated banner: a race car driving through the rain" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/jupyter-notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/seasons-2014--2025-c0392b" alt="Seasons 2014-2025">
  <img src="https://img.shields.io/badge/status-in%20progress-yellow" alt="Status: in progress">
</p>

# Rain, Grid and Overtakes: how weather shapes Formula 1 races

How does the weather affect the chances of Formula 1 drivers winning? How do weather conditions relate to the positions drivers gain or lose from the starting grid, and to the amount of overtaking in a race?

Group project for Foundations of Data Science (MSc Data Science, 2026/27).

## Analytical goals

- **Predictive:** predict whether the chances of overtaking are higher or lower under given weather conditions.
- **Descriptive / exploratory:** identify which weather factors (rain, temperature, wind, humidity) are most strongly associated with positions gained or lost and with the number of overtakes, and how weather changes the chance of winning from a given grid position.

The analysis covers the 2014–2025 seasons. The 2026 season is left out: its cars follow a new set of technical rules, and as those rules only started in 2026 there are far fewer races under them than under the earlier rule sets (2014-2021 and 2022-2025), so one partial season of different cars would be a small group that behaves differently. Models are compared in pairs: an interpretable model (logistic regression) and a black-box model (random forest) explained with SHAP (lecture L10, Explainability).

## Data sources

| Source | Used for | URL | Licence | Version / download date |
|---|---|---|---|---|
| Formula 1 World Championship (Ergast data, Kaggle) | race results, grid and finishing positions, circuits, status | https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020 | CC0 1.0 | reference dataset |
| RaceData (TracingInsights, updated copy of the same Ergast tables, plus safety car, VSC and red-flag tables and the lap_times and pit_stops tables) | same tables through the 2026 season (the analysis uses 2014-2025), lap-by-lap positions and pit stops for the overtake count | https://github.com/TracingInsights/RaceData | CC0 1.0 | commit fdaf8bc, 2026-11-30 |
| Open-Meteo Historical Weather API | hourly rain, temperature, wind at each circuit during the race | https://open-meteo.com/en/docs/historical-weather-api | CC BY 4.0 | ERA5-Land reanalysis, fetched on first run |
| TracingInsights raw session data (official F1 live timing), fetched with the FastF1 library | trackside weather (air and track temperature, humidity, rainfall, wind) from 2018, to compare with Open-Meteo | https://tracinginsights.com/analysis/download-raw-data/ , https://github.com/theOehrly/Fast-F1 | see source | FastF1 3.10.0, fetched on first run |
| RacingPass overtaking counts | validation sample, copied by hand: overtakes per Grand Prix for a few races, used only to check the overtake count computed from lap data | https://racingpass.net/past-seasons/ | terms of use to be checked | `data/raw/racingpass_sample.csv` (season, race, overtakes), copied by the project owner |
| Wikipedia circuit articles | circuit length, number of corners, street circuit | https://en.wikipedia.org | CC BY-SA 4.0 | articles as of 2026-11-30 |

## Known data issues

- Some entries are missing their starting or finishing position, or have them entered incorrectly.
- Team and driver names change over time (for example Toro Rosso → AlphaTauri → RB).
- Some races are not representative, such as the 2021 Belgian GP (no racing laps, half points).
- Different sources report different weather conditions for the same race: Open-Meteo is a regional reanalysis, the trackside data is measured at the circuit.
- Lap and session times differ between sources and formats.

## Data cleaning and integration

Missing or inconsistent values are cross-referenced with a second source. When a record is confirmed by both sources, the information is merged into a single row so that it is not counted twice. Entries that cannot be completed from any source are excluded.

Names are standardized before matching. Records are matched exactly where possible, then by string similarity with manual review of borderline cases. Renamed teams are mapped to one team lineage with a conversion table.

The integrated data follows a relational model: one table of race entries (driver × race) and one table of races (weather, overtakes, circuit, safety cars), linked by race. Derived variables include the change in position (grid minus finishing position).

## Features

The variables used for prediction are chosen and justified in the notebook. Each feature is known before or at the start of the race, and each comes with a reason for its inclusion:

| Group | Features | Why |
|---|---|---|
| Weather | rain in the race window, air and track temperature, wind, humidity | the factors under study; rain lowers grip and changes strategy |
| Circuit | length, number of corners, street circuit | some tracks are hard to overtake on regardless of weather |
| Starting position | grid position | drivers starting further back have more positions to gain |
| Team strength | recent team form | separates the effect of weather from the effect of a fast car |

## Ethics

The project uses public race results and weather records. The results concern named professional drivers and are public; no personal attributes beyond race performance are used. Results describe associations in historical data and are not judgements of drivers or teams.

## How to run

Create an environment with Python 3.11, either with conda or with a venv, and install the pinned requirements.

```
conda create -n f1-weather python=3.11
conda activate f1-weather
pip install -r requirements.txt
```

or

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`setuptools` is pinned to 80.10.2 (ydata-profiling needs `pkg_resources`, removed in setuptools 82).

Then run the notebook. The first run fetches hourly weather into `data/raw/weather/` (one JSON per race, needs internet); later runs read that cache.

The first run also downloads the trackside weather with FastF1 into `data/raw/trackside_weather/` (needs internet and is slow: one download per race). The trackside download is limited to 500 calls per hour, so the first fetch takes two or three runs about an hour apart. FastF1 keeps its own download cache in `~/.fastf1_cache`, outside the repository. FastF1 signs in to a Formula 1 account when `F1_USERNAME` and `F1_PASSWORD` are set as environment variables; without them it continues unauthenticated.

```
jupyter nbconvert --to notebook --execute f1_weather_overtaking.ipynb --output f1_weather_overtaking.ipynb
```
