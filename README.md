# Optimising transport flows and air quality in Nice

## IMREDD internship — 2025

**May–August 2025 · Nice**

During my internship I mapped journeys, studied seasonal traffic patterns and modelled how transport relates to pollution. The first section of the [PDF report](nice_traffic_pollution_report.pdf) covers these assignments.

## Independent study in 2026

**How can Nice optimise transport flows to improve air quality?**

I extended the study to all 51 municipalities in the metropolitan area. I examined commuting patterns, hourly AtmoSud observations and weather data to assess whether changing delivery times could help.

In a scenario with 100 hypothetical deliveries, 30 move by up to two hours. Schedules selected with 2024 winds reduce the simulated residential tracer index by 14.1% when tested with 2025 winds. Measuring the effect on actual NO₂ would require a field trial.

[Manim film, 1 min 55 s](video/nice_traffic_pollution_video.mp4) · [Captions](video/nice_traffic_pollution_video.en.vtt) · [LaTeX](report/report.tex) · [Python](analyse.py) · [Sources](SOURCES.md) · [Version française](https://github.com/Ashraf-Parasha/flux-pollution-nice)

The [film source](film/README.md) uses the results from this study. The [previous analysis](archive/initial-study/) is archived separately.

## Reproducing the study

Run the following commands in a Python 3.12 virtual environment from the repository root.

    python -m pip install -r requirements.txt
    python analyse.py
    python figures.py
    python verifier.py

The scripts run offline after installation. The files under `data/` hold the input extracts. The analysis produces 33 timing scenarios in `resultats.json`, the allocation matrix in `affectation.csv` and 2025 hourly forecasts in `previsions.csv`. The reference scenario is `2_30`. Both language editions use identical Python variable and file names.

Run `pdflatex report.tex` twice in `report/` to compile the illustrated report. The plots are already in `report/figures/`. Update the text and captions if the observations change.
