# San Diego Traffic Collisions Analysis (COGS 108)

Team data science project from COGS 108 (Data Science in Practice) at UC San Diego, Fall 2026. Final report graded 13.33/13; course grade A+.

## Overview

We analyzed **78,439 San Diego traffic collision records** merged with **NOAA GHCN-Daily weather data for 4,238 days** (100% match by date) to study how time of day, weather, and collision circumstances relate to injury severity.

## Data

- San Diego police collision records (78,439 rows after cleaning)
- NOAA GHCN-Daily weather observations (San Diego station), merged on date

## Methods

- Data cleaning and feature engineering in Python (pandas, NumPy)
- Exploratory data analysis with Matplotlib
- Group comparisons and hypothesis testing (e.g., fatality rates by time of day, hit-and-run vs. non-hit-and-run injury rates)

## Key finding

Nighttime collisions were far deadlier: a **0.97% fatality rate at night vs. 0.39% in daytime**. (The apparently lower injury rate for hit-and-run collisions is a recording artifact — minor hit-and-runs are underreported — not evidence that hit-and-run is safer.)

## Notebooks

- `01-DataCheckpoint.ipynb` — data sourcing, cleaning, and weather merge
- `02-EDACheckpoint.ipynb` — exploratory analysis, including day vs. night patterns

## Team

Five-member team project. My contributions included the data checkpoint and EDA on time-of-day patterns (day vs. night fatality analysis).

## Author

Xingyu (Alan) Gong — UCSD Data Science, class of 2029. Seeking a Summer 2027 data science / data engineering internship. More projects: [llm-data-pipeline](https://github.com/xingyugong/llm-data-pipeline).
