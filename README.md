# ST312 Project: Understanding Performance Dynamics in Modern Formula 1

**Candidates:** 60276, 61881

## Overview

This project analyses Formula 1 performance dynamics using telemetry, timing, and results data from 2018–2025. Two research questions:

1. **Qualifying-Race Performance Correlation (RQ1)**: How does qualifying position predict race outcomes across different circuit types and regulation eras?
2. **Intra-Team Performance Dynamics (RQ2)**: Does statistical evidence from lap times, pit stops, qualifying, and sector times indicate systematic performance differences between teammates?

## Project Structure

```
st312/
├── README.md                  # This file
├── requirements.txt           # Python dependencies
├── code/
│   ├── data_utils.py          # Data loading utilities
│   ├── rq1.ipynb              # RQ1 analysis (qualifying vs race)
│   └── rq2.ipynb              # RQ2 analysis (teammate dynamics)
├── data/                      # Cleaned datasets (CSV + parquet)
└── images/                    # Generated plots
```

`f1_cache/` (FastF1's local cache) is gitignored — it is rebuilt automatically from the FastF1 API the first time the notebooks run.

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

Key libraries: `fastf1`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`, `jupyter`.

### 2. Run the notebooks

```bash
jupyter notebook
```

Open in order:
1. `code/rq1.ipynb` — qualifying vs race analysis
2. `code/rq2.ipynb` — teammate comparison analysis

The first run downloads ~17 GB of FastF1 cache data (sessions across 2018–2025). Subsequent runs read from the local cache and are much faster.

## Research Questions

### RQ1: Qualifying-Race Performance Correlation

**Question:** What is the relationship between qualifying performance and final race standings across different circuit types and regulatory eras?

Sub-questions:
- **RQ1a** — does the relationship change with circuit type / overtaking difficulty?
- **RQ1b** — did the 2022 regulation change (designed to improve overtaking) shift the relationship?

**Methods:**
- Spearman correlation between qualifying and race position
- Multinomial logistic regression with elastic-net regularisation, predicting a 3-class outcome (`Podium`, `Points`, `NoPoints`)
- Interaction terms: `QualiPos × Era`, `QualiPos × CircuitType`
- Time-series analysis: lag-1 autocorrelation of lap-by-lap track position as a measure of in-race overtaking difficulty

### RQ2: Intra-Team Performance Dynamics

**Question:** Do lap times, pit stops, tyre allocation, qualifying, and sector times reveal systematic performance differences between teammates?

**Methods:**
- Linear mixed effects models on lap times (random effect per race)
- Per-team paired t-tests on teammate gaps
- Chi-square tests on tyre compound allocation
- Qualifying-gap regression and sector-by-sector decomposition

## Data Source

[FastF1](https://docs.fastf1.dev/) — wraps the official F1 timing API and the Jolpica/Ergast race-results API.

- Coverage: 2018–2025 (8 seasons, ~170 races)
- Granularity: lap-by-lap timing per driver per session

## Outputs

Generated CSV / parquet files (under `data/`):

- `event_driver_df.csv` — RQ1 driver-event observations
- `all_laps.parquet`, `all_pit_stops.parquet`, `all_quali.parquet`, `sector_data.parquet` — RQ2 raw data
- `teammate_gaps.csv`, `teammate_lap_gaps.csv`, `teammate_pit_gaps.csv`, `teammate_quali_gaps.csv` — RQ2 derived gaps
- `combined_lap_pit.csv`, `combined_quali_race.csv`, `compound_allocation.csv` — RQ2 combined views
- `ts_summary.csv`, `ts_table.csv` — RQ1 time-series outputs

Plots are saved under `images/`.

## License

Academic use only — ST312 Project, London School of Economics.
