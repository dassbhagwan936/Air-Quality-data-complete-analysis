# Delhi NCR Air Quality Analysis
Bhagwan Dass | Data Analytics Project

End-to-end exploratory analysis of 1,000 synthetic daily city observations across Delhi, Noida, Ghaziabad, Gurugram and Faridabad, July 2025 to January 2026. The dataset is simulated and not official air quality or AQI data.

## Run locally
Extract this folder, open a terminal inside it, then run:
```bash
python -m pip install -r requirements.txt
python -m notebook
```
Open `air_quality_analysis.ipynb` and run all cells in order. Alternatively run `python air_quality_analysis.py` from the project directory (close each chart window to continue). Outputs are saved in `outputs/`.

## Workflow
Inspect data, remove duplicate and incomplete records, parse dates, calculate NumPy statistics, aggregate by city and month, visualize six charts, assemble and export a dashboard.

![Dashboard](outputs/air_quality_dashboard.png)

## Data limitations
The sample uses simulated concentrations and weather readings. January is partial. Complete-case removal is a teaching decision and may introduce bias. Correlation does not imply causation. No official AQI or health recommendations are calculated.
