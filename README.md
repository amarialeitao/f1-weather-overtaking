<p align="center">
  <img src="assets/banner.svg" alt="Animated banner: one race car overtaking another in the rain" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11%20%7C%203.13-3776AB?logo=python&logoColor=white" alt="Python 3.11 and 3.13">
  <img src="https://img.shields.io/badge/jupyter-notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/data-pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/models-scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/seasons-2014--2025-c0392b" alt="Seasons 2014-2025">
  <img src="https://img.shields.io/badge/status-data%20and%20models%20done%2C%20paper%20in%20progress-yellow" alt="Status: data and models done, paper in progress">
</p>

# Rain, Grid and Overtakes: how weather shapes Formula 1 races

How does the weather affect the chances of Formula 1 drivers winning? How do weather conditions relate to the positions drivers gain or lose from the starting grid, and to the amount of overtaking in a race?

Group project for Foundations of Data Science (MSc Data Science, 2026/27). Everything is in one notebook, `f1_weather_overtaking.ipynb`.

## Analytical goals

- **Predictive:** classify whether a race has more overtakes than the median of the training seasons (`overtakes_high`), and whether a finisher gains positions from the grid (`gained`), given the weather and the circuit.
- **Descriptive / exploratory:** rank the weather factors (rain, temperature, wind, humidity) by their association with positions gained, overtakes and the win rate from each grid position. Humidity is not in the Open-Meteo request, so it is only described for the 43 races with trackside data.

The analysis covers the 2014 to 2025 seasons. The 2026 season is left out: its cars follow a new set of technical rules, and as those rules only started in 2026 there are far fewer races under them than under the earlier rule sets (2014-2021 and 2022-2025), so one partial season of different cars would be a small group that behaves differently. Models are compared in pairs: an interpretable model (logistic regression) and a black-box model (random forest) explained with SHAP (lecture L10, Explainability). The models train on 2014-2021 and are tested on 2022-2025.

## Results

<p align="center">
  <img src="assets/lights_out.svg" alt="Five start lights come on one by one and go out" width="420">
</p>

Rain is not the great leveller. With the combined rain label, finishers of wet races gain more places, but the gain comes from the cars that retire: once retirements are counted, rain no longer changes the chance of gaining places, and with the Open-Meteo label alone the finisher result is not clear either. Rain is not linked to the amount of overtaking. Where a driver starts, how fast the car is and the circuit decide far more than the weather.

<p align="center">
  <img src="assets/results_card.svg" alt="Classification of the factors: grid position, team form and qualifying gap first; wind and temperature with no clear effect; rain as a retirement" width="640">
</p>

- **Positions gained by finishers:** a finisher in a wet race has 1.52 times the odds of gaining places (95% CI 1.12 to 2.07), with grid, qualifying gap, team form and circuit held fixed.
- **The same, over all starters:** with a retirement counted as no gain, the wet odds ratio is 1.07 (95% CI 0.83 to 1.36). Wet races lose more cars, and the cars behind move up without passing anyone.
- **Drivers of one race are not independent:** resampling whole races widens the finisher interval to 0.96 to 2.32, which includes 1.
- **Overtakes:** no rain effect, as a high or low race (odds ratio 0.88, 95% CI 0.29 to 2.64) or as a count (quasi-Poisson rate ratio 1.00, 95% CI 0.79 to 1.26). The count model rules out large effects.
- **Temperature and wind:** no clear association with either outcome.
- **Models:** the race-level models are close to chance or below it on the test seasons (2022 to 2025; logistic regression accuracy 0.396, Random Forest 0.538, majority baseline 0.451); the finisher model beats the grid rule (accuracy 0.700 against 0.673), mostly through the grid itself.
- **Rain label:** with the Open-Meteo rain label alone the overtake result is the same (odds ratio 1.02), but the finisher result is weaker and no longer clear (wet odds ratio 1.27, 95% CI 0.88 to 1.85). The combined label adds 13 races that are wet at the track and dry in Open-Meteo.
- **Weather data:** the Open-Meteo label agrees with race reports in 10 of 17 known races; 6 of the 10 races reported as wet have 0.3 mm or less in the window, so the reanalysis misses rain in known wet races.

<p align="center">
  <img src="reports/figures/eda_positions_gained_wet_dry.png" alt="Positions gained by finishers in dry and wet races" width="49%">
  <img src="reports/figures/shap_global_entries.png" alt="Mean absolute SHAP value per feature in the finisher model" width="49%">
</p>

## Pipeline

```mermaid
flowchart LR
    A[RaceData<br/>results, laps, events] --> C[Profiling<br/>and quality]
    B[Open-Meteo<br/>hourly weather] --> C
    W[Wikipedia<br/>circuit features] --> C
    T[F1 live timing<br/>trackside weather] --> C
    R[RacingPass<br/>10-race sample] --> C
    C --> D[Cleaning and<br/>entity matching]
    D --> E[Overtake count<br/>from lap positions]
    D --> F[Wet label:<br/>Open-Meteo + trackside]
    E --> G[(races + race_entries)]
    F --> G
    G --> H[Features]
    H --> I[Logistic regression<br/>and Random Forest]
    I --> J[Odds ratios<br/>and SHAP]
```

## Data sources

<details>
<summary>Show</summary>

| Source | Used for | URL | Licence | Version / download date |
|---|---|---|---|---|
| RaceData (TracingInsights mirror of the Ergast/Jolpica tables, with safety car, VSC, red-flag, lap_times and pit_stops tables); the copy loaded by the notebook | results, grid, qualifying, races, circuits, status, team names, lap-by-lap positions and pit stops for the overtake count, safety car and red-flag events | https://github.com/TracingInsights/RaceData | CC0 1.0 | commit fdaf8bc9db917b9e44a6caeb0447282ebccee9f2, downloaded 2026-11-30 |
| Open-Meteo Historical Weather API, ERA5 reanalysis family requested explicitly (`models=era5_seamless`: ERA5-Land, with ERA5 where the land cell is water) | hourly precipitation, temperature and wind at each circuit over the two hours from the race start | https://open-meteo.com/en/docs/historical-weather-api | CC BY 4.0 | fetched December 2026, cached in `data/raw/weather_era5/` |
| Formula 1 live timing data, fetched with the FastF1 library | trackside weather (rain, air temperature, wind, humidity) for 43 races of 2018-2025, to check and correct the Open-Meteo rain label | https://github.com/theOehrly/Fast-F1 | data of the Formula 1 companies; reused here only in a limited way, for education and research | FastF1 3.10.0, fetched December 2026. cached per race in `data/raw/trackside_weather/` (submission branch only) and summarised in `data/processed/trackside_weather.csv` |
| RacingPass overtaking counts | validation sample, copied by hand: overtakes per Grand Prix for 10 races, used only to check the overtake count computed from lap data | https://racingpass.net/past-seasons/ | terms of use to be checked | `data/raw/racingpass_sample.csv` (season, race, overtakes), copied December 2026 |
| Wikipedia circuit articles | circuit length, number of corners, street circuit | https://en.wikipedia.org | CC BY-SA 4.0 | articles as of 2026-11-30 |

</details>

## Known data issues

<details>
<summary>Show</summary>

- Some entries are missing their starting or finishing position, or have them entered incorrectly.
- Team and driver names change over time (for example Toro Rosso, then AlphaTauri, then RB).
- Some races are not representative, such as the 2021 Belgian GP (no racing laps, half points).
- Different sources report different weather conditions for the same race: Open-Meteo is a regional reanalysis, the trackside data is measured at the circuit.
- Lap and session times differ between sources and formats.

</details>

## Data cleaning and integration

<details>
<summary>Show</summary>

Names are normalised (lowercase, accents and spaces removed) before matching. Event tables, circuits and teams are matched to RaceData keys exactly where possible, then by string similarity with rules and manual review of borderline cases. Renamed teams are mapped to one team lineage with a conversion table. Qualifying times are converted to seconds.

Rows and races that cannot be used are dropped and listed in the notebook: 11 non-starters (status "Withdrew" with 0 laps), the Qatar GP 2025, whose grid is empty for every driver, and the Belgian GP 2021, which is flagged as not representative (1 lap for half points) and left out. The grid is renumbered among the cars that started, and a pit-lane start gets the last grid place. Overtakes are counted from lap-by-lap positions, without pit-stop laps, safety car and VSC laps and restart laps, and the Chinese GP 2014 count stops at lap 54, where the result was taken. The rain label `wet_fused` is the Open-Meteo label, replaced by the trackside label in the 11 of 43 checked races where the two disagree.

The integrated dataset follows a relational model: `races.csv` (one row per race: weather, circuit, events, overtakes) and `race_entries.csv` (one row per driver and race: grid, result, positions gained), joined by `raceId`. The model tables `features_races.csv` and `features_entries.csv` are derived from it.

</details>

## Features

<details>
<summary>Show</summary>

The features are chosen and justified in section 6 of the notebook. `wet_fused` is used in the main run and `wet_openmeteo` in the robustness run; the two never enter a model together.

| Feature | Level | Used for | Source |
|---|---|---|---|
| `wet_fused` (0/1) | race | both targets, main run | Open-Meteo rain label, corrected with trackside data |
| `wet_openmeteo` (0/1) | race | both targets, robustness run | Open-Meteo, at least 0.5 mm in the race window |
| `temp_c` | race | both targets | Open-Meteo, mean air temperature over the race window |
| `wind_kmh` | race | both targets | Open-Meteo, mean wind speed over the race window |
| `length_km` | race | both targets | Wikipedia |
| `corners` | race | both targets | Wikipedia |
| `street` (0/1) | race | both targets | Wikipedia |
| `era_2022` (0/1) | race | built, left out of the models (0 in every training row) | 1 from 2022 |
| `n_starters` | race | both targets | RaceData results |
| `circuit_prev_overtakes` | race | both targets | median overtake count at the circuit in earlier seasons |
| `grid` | driver | `gained` | RaceData results, renumbered |
| `quali_gap_pct` | driver | `gained` | RaceData qualifying, gap to pole in per cent |
| `quali_missing` (0/1) | driver | built, left out of the models (every such finisher gained places) | qualifying |
| `team_form` | driver | `gained` | points of the team lineage in its previous 5 races |

`precip_mm` is not used next to a wet label, and humidity is not in the Open-Meteo request, so neither is a model feature.

</details>

## Ethics

The project uses public race results and weather records. The results concern named professional drivers and are public; no personal attributes beyond race performance are used. Results describe associations in historical data and are not judgements of drivers or teams.

## How to run

<details>
<summary>Show</summary>

Create an environment with Python 3.11 or 3.13 (tested with Python 3.11 and 3.13), either with conda or with a venv, and install the pinned requirements.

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

Then run the notebook. It rebuilds every file in `data/processed/` from `data/raw/`. The first run fetches hourly weather into `data/raw/weather_era5/` (one JSON per race, needs internet); later runs read that cache.

This submission branch includes the per-minute trackside files in `data/raw/trackside_weather/`; the public branch keeps only the per-race table, because the timing data belong to Formula 1. When the files are missing, the notebook downloads them with FastF1 (needs internet and is slow: one download per race). The download is limited to 500 calls per hour, so the first fetch takes two or three runs about an hour apart. Without them the notebook still runs: it uses the per-race table `data/processed/trackside_weather.csv` and skips the profiling of the raw samples. FastF1 keeps its own download cache in `~/.fastf1_cache`, outside the repository. FastF1 signs in to a Formula 1 account when `F1_USERNAME` and `F1_PASSWORD` are set as environment variables; without them it continues unauthenticated.

Trackside weather: data from the Formula 1 live timing service, obtained with FastF1. FastF1 is unofficial and not associated with the Formula 1 companies. F1, FORMULA 1 and related marks are trademarks of Formula One Licensing B.V.

```
jupyter nbconvert --to notebook --execute f1_weather_overtaking.ipynb --output f1_weather_overtaking.ipynb
```

</details>
