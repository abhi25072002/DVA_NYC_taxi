<div align="center">

<img src="docs/logo.svg" alt="NYC Taxi Mobility Analysis - shuttle route discovery from 93M taxi trips" width="820"/>

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Data](https://img.shields.io/badge/NYC%20TLC-93M%20trips-e3b341)](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Which NYC taxi corridors are busy enough, and time-concentrated enough, to deserve a dedicated shuttle? This project mines 93 million yellow-cab trips (2023-2025) to find out, and ships an interactive three-dashboard Streamlit app to explore the answer.**

Georgia Tech CSE 6242 (Data and Visual Analytics) team project.

</div>

---

## The idea

A shuttle route only makes sense where demand is high *and* concentrated: same corridor, same hours, day after day. So the pipeline:

1. cleans and aggregates ~93M trips from NYC TLC parquet files
2. clusters pickup/dropoff zones spatially (KMeans and DBSCAN, volume-weighted)
3. finds time-period-specific hubs (morning rush vs evening vs night)
4. builds origin-destination networks between clusters
5. flags "metamorphic" routes: corridors whose demand swings 3x or more between time periods, the ideal shape for a time-specific shuttle

Some discovered routes swing far harder than 3x. The route detail view below shows a corridor that does 12,349 trips in the late morning and as few as 2 in its quietest period.

## The app

```bash
streamlit run App.py
```

### Visual Explorer: 3D OD flow map

93M trips filtered by date, hour, holidays, and cluster, rendered as pydeck arcs over the city, with a cluster presence map and demand timelines below.

<div align="center">
<img src="docs/screenshots/explorer-overview.png" alt="Explorer tab: 93 million trips with date, hour and cluster filters" width="820"/>
<img src="docs/screenshots/od-flow-arcmap.png" alt="3D arc map of the highest-flow OD corridors" width="820"/>
<img src="docs/screenshots/cluster-presence-map.png" alt="KMeans cluster presence map over NYC" width="820"/>
</div>

### Temporal Shuttle Patterns

Routes ranked by volume ratio (busiest period / quietest period), with per-route drilldowns.

<div align="center">
<img src="docs/screenshots/shuttle-patterns.png" alt="Routes ranked by volume ratio" width="820"/>
<img src="docs/screenshots/route-details.png" alt="Route detail: 12,349 trips in late morning, volume ratio 6174x" width="820"/>
</div>

### OD Network: Sankey view

Flow volumes between origin and destination clusters, by time of day.

<div align="center">
<img src="docs/screenshots/od-sankey.png" alt="Sankey diagram of morning OD flows between clusters" width="820"/>
</div>

## Pipeline

```mermaid
flowchart LR
    RAW[(NYC TLC parquet<br/>33 months, ~1.8 GB)] --> S1[01 data cleaning<br/>filter + aggregate]
    S1 --> S2[02 spatial clustering<br/>KMeans / DBSCAN,<br/>volume-weighted]
    S2 --> S3[03 spatio-temporal<br/>clustering + hubs]
    S3 --> S4[04 OD network<br/>analysis]
    S4 --> S5[05 temporal shuttle<br/>patterns]
    S2 & S3 & S4 & S5 --> P[(taxi_processed/<br/>small parquets)]
    P --> APP[Streamlit App.py<br/>3 dashboards]
```

The heavy lifting happens once, offline; the app reads only the small processed parquets in `taxi_processed/`, which are **bundled in this repo**. Clone and run, no data download needed.

## Quick start

```bash
git clone https://github.com/abhi25072002/DVA_NYC_taxi.git
cd DVA_NYC_taxi
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
streamlit run App.py
```

The app opens at `http://localhost:8501`.

> `geopandas` needs GDAL/PROJ/GEOS. On macOS: `brew install gdal geos proj` first if pip has trouble.

## Rebuilding from raw data (optional)

Only needed if you want to reproduce or extend the processed datasets:

1. Download yellow taxi trip parquets (2023-2025) from the [NYC TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) into `taxi_raw/taxt_data_23_25/`.
2. Run the pipeline in order:

```bash
python 01_data_cleaning.py              # 10-30 min: clean + aggregate
python 02_spatial_clustering.py         # 5-10 min: KMeans/DBSCAN zones
python 03_spatio_temporal_clustering.py # 5-10 min: hubs per time period
python 04_OD_network_analysis.py        # 2-5 min: cluster-to-cluster networks
python 05_temporal_shuttle_patterns.py  # 2-5 min: metamorphic route detection
```

## Project structure

```
DVA_NYC_taxi/
├── App.py                          # Streamlit entry: 3 tabs
├── visual_app.py                   # Tab 1: 3D OD explorer (pydeck)
├── shuttle_pattern_app.py          # Tab 2: temporal shuttle patterns
├── od_sankey_app.py                # Tab 3: OD Sankey (plotly)
├── 01..05_*.py                     # Offline pipeline stages
├── taxi_processed/                 # Bundled processed parquets (app inputs)
├── taxi_zones/                     # NYC taxi zone shapefile
├── taxi_zone_lookup.csv            # Zone ID to borough/zone names
└── docs/                           # Logo + dashboard screenshots
```

## Team 13

- [Abhishek Dharmadhikari](https://github.com/abhi25072002)
- [Ramya Polaki](https://github.com/ramyapolaki)

Original team development happened in [ramyapolaki/DVA_NYC_taxi](https://github.com/ramyapolaki/DVA_NYC_taxi); this repo is a lightweight copy without the 1.8 GB of raw trip data.

## License

[MIT](LICENSE)
