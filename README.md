# FieldWise (AGRO-SAT) — NASA Agroclimatology & Crop Rotation Intelligence

[![Live App](https://img.shields.io/badge/Live_Demo-FieldWise_AGRO--SAT-059669?style=for-the-badge&logo=streamlit&logoColor=white)](https://fieldwise-agrosat.streamlit.app/)
[![NASA Space Apps](https://img.shields.io/badge/NASA_Space_Apps-Field_Shift_Challenge-0d9488?style=for-the-badge&logo=nasa&logoColor=white)](https://power.larc.nasa.gov/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-334155?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Bilingual](https://img.shields.io/badge/Language-English_%7C_हिन्दी-047857?style=for-the-badge)](https://fieldwise-agrosat.streamlit.app/)

**Live Application:** [https://fieldwise-agrosat.streamlit.app/](https://fieldwise-agrosat.streamlit.app/)  
**Challenge:** NASA Space Apps Challenge — *#3 Field Shift: Adapting Farms with NASA Data*  
**Team:** **MeteoriteEaters** (Harshit Bhatt, Abhishek Verma, Shubham Joshi)  

---

## Overview

**FieldWise (AGRO-SAT)** is an interactive agroclimatology and **3-season annual crop rotation (`Kharif → Rabi → Zaid`)** decision-support dashboard built for Indian farmers and agricultural extension workers.

Continuous monocropping and erratic monsoons deplete soil nitrogen, lock in crop-specific pests, and expose smallholder farms to water stress—while costly on-farm weather sensors remain out of reach for most rural communities. FieldWise bridges this gap by combining live **NASA POWER** satellite telemetry with **ICAR (Indian Council of Agricultural Research)** agronomy guidelines, helping farmers compare multi-season planting sequences tailored to their exact district, soil type, irrigation supply, and farm acreage.

---

## Key Features

- **Live NASA POWER Satellite Telemetry:** Queries point-based agroclimatology (`AG`) observations—surface air temperature (`T2M`), bias-corrected precipitation (`PRECTOTCORR`), top-layer soil wetness (`GWETTOP`), and solar irradiance (`ALLSKY_SFC_SW_DWN`)—without requiring physical field hardware.
- **All-India Two-Field Geocoding & Spatial Sector Map:** Supports all **28 Indian States and 8 Union Territories** with district/city coordinate resolution and interactive site mapping.
- **Interactive 3-Season Pathway Comparator:** Ranks the top 4 annual rotation pathways (`Options A–D`) across thermal fit, water demand sequences, botanical family diversity, and 3-season net nitrogen balance, complete with a **visual 3-phase seasonal timeline**.
- **Dynamic Hectare-Scale Impact Calculator:** Scales biological nitrogen/urea offset (`kg N-eq saved`) and multi-family pest-break impact directly to the user's farm area (`ha`).
- **Agroclimatology Trends & Crops Rotation Matrix:** Includes dual-axis Plotly climate/soil-moisture charts and a searchable All-India crop comparison table with ICAR citations.
- **100% Bilingual UX (`English` / `हिन्दी`) & Offline Farm Plan Export:** One-click language switching across the entire UI plus a downloadable `.txt` advisory report for offline field use and **Krishi Vigyan Kendra (KVK)** consultations.

---

## NASA Open Data & Scientific Architecture

FieldWise queries the **NASA Langley Research Center POWER Agroclimatology API**, backed by assimilated Earth-observation reanalysis (**NASA GMAO MERRA-2**) and satellite radiation-budget missions (**NASA CERES**):

| NASA Parameter | Metric | Underlying Source | Role in FieldWise |
| :--- | :--- | :--- | :--- |
| **`T2M`** | 2m Surface Air Temperature (`°C`) | NASA GMAO MERRA-2 | Evaluates crop thermal compatibility across *Kharif*, *Rabi*, and *Zaid* seasons. |
| **`PRECTOTCORR`** | Bias-Corrected Precipitation (`mm`) | NASA GMAO MERRA-2 | Computes monthly rainfall baselines and rainfall variability risk via Coefficient of Variation (`CV`). |
| **`GWETTOP`** | Surface Soil Wetness (`0–1` / `%`) | NASA GMAO MERRA-2 | Matches crop water demand sequences with natural top-layer soil moisture. |
| **`ALLSKY_SFC_SW_DWN`** | All-Sky Surface Solar Irradiance (`MJ/m²`) | NASA CERES | Assesses seasonal solar energy available for crop photosynthesis and growth. |

### NASA Resources Used
- [NASA POWER Project (Prediction Of Worldwide Energy Resources)](https://power.larc.nasa.gov/)
- [NASA POWER Agroclimatology API & Documentation](https://power.larc.nasa.gov/docs/)
- [NASA POWER Data Access Viewer (DAV)](https://power.larc.nasa.gov/data-access-viewer/)
- [NASA GMAO MERRA-2 Reanalysis Data](https://gmao.gsfc.nasa.gov/gmao-products/merra-2/)
- [NASA CERES Solar & Earth Radiation Budget Data](https://ceres.larc.nasa.gov/)
- [NASA Earthdata — Agriculture Production Resources](https://www.earthdata.nasa.gov/topics/human-dimensions/agriculture-production)

---


## Repository Structure

```text
FieldWise/
├── .streamlit/
│   └── config.toml          # Emerald/Teal WCAG-accessible theme configuration
├── components/
│   ├── __init__.py
│   └── ui_cards.py          # Custom SVG branding, KPI telemetry cards & HTML matrix table
├── data/
│   ├── __init__.py
│   └── crops.py             # Indian States/UTs, EN/HI translations & ICAR crop dataset
├── engine/
│   ├── __init__.py
│   └── recommender.py       # 3-season rotation scoring, nitrogen balance & CV risk engine
├── services/
│   ├── __init__.py
│   └── nasa_power.py        # District geocoding & NASA POWER REST API client
├── app.py                   # Main Streamlit dashboard & Plotly visual analytics
├── requirements.txt         # Python runtime dependencies
└── README.md                # Project documentation
