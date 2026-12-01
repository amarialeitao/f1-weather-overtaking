# Driver or Car? Explaining Formula 1 race outcomes

How much of an F1 race outcome is explained by the car versus the driver, and did the 2022 ground-effect regulations shift that balance?

The analysis covers the 2014-2026 seasons (2013 is loaded only as history for rolling features). A classification model predicts whether an entry finishes in the top 10, and the explanation is split by feature group (car, driver, context) in two regulation eras.

## How to run

Create an environment with Python 3.11, either with conda or with a venv, and install the pinned requirements.

```
conda create -n fcd-f1 python=3.11
conda activate fcd-f1
pip install -r requirements.txt
```

or

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`setuptools` is pinned below 81 because ydata-profiling imports `pkg_resources`, which later versions removed.

Then run the notebook. The first run fetches hourly weather into `data/raw/weather/` (one JSON per race, needs internet); later runs read that cache.

```
jupyter nbconvert --to notebook --execute fcd_f1.ipynb --output fcd_f1.ipynb
```

## Data sources

| Source | URL | Licence | Version | Download date |
|---|---|---|---|---|
| RaceData (TracingInsights mirror of the Ergast/Jolpica F1 data) | https://github.com/TracingInsights/RaceData | CC0 1.0 | commit fdaf8bc | 2026-11-30 |
| Wikipedia (circuit articles) | https://en.wikipedia.org | CC BY-SA 4.0 | articles as of 2026-11-30 | 2026-11-30 |
| Open-Meteo Historical Weather API | https://open-meteo.com | CC BY 4.0 | ERA5-Land reanalysis | fetched on first run |
