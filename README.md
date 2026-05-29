# 💧 Tra-Cy — Groundwater Depletion Attribution Engine

**SmartEarth 2026 Hackathon | Water Resource Management Track | Team Cupcakes**

---

## Overview

Tra-Cy attributes groundwater depletion stress to specific industrial sectors using **real Sentinel-1 InSAR subsidence data**, published usage information, and CHIRPS rainfall records. It then simulates reduction scenarios to identify which sector's pumping cut delivers the **highest aquifer recovery impact**.

**Pilot Region:** Rajasthan, India  
**Version:** MVP v1.0

---

## Features

| Page | Description |
|---|---|
| 🏠 Home | Crisis overview, global stats, solution teaser |
| 🗺 Interactive Map | GEE-powered InSAR heatmap + CHIRPS rainfall anomaly |
| 📊 Sector Attribution | RF + Ridge ML attribution engine (pie, bar, comparison) |
| 🔄 Recovery Simulator | Physics-informed what-if sliders → animated recovery charts |
| 📜 Policy Context | Rajasthan GW Act 2024 + CGWB + CGWA alignment |
| ℹ️ About | Team, methodology, data sources |

---

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. (Optional) Authenticate Google Earth Engine
earthengine authenticate
# Then in gee_integration.py, set your GEE project ID

# 3. Run the app
streamlit run app.py
```

The app runs in **fallback mode** without GEE credentials — all features work with high-fidelity synthetic data calibrated to CGWB 2024 assessments.

---

## Project Structure

```
Tra-Cy/
├── app.py                    # Main Streamlit application
├── custom_css.py             # Full design system (CSS variables + components)
├── requirements.txt
├── .streamlit/config.toml    # Theme configuration
├── src/
│   ├── __init__.py
│   ├── data_loader.py        # Synthetic sectoral data generation
│   ├── gee_integration.py    # GEE + CHIRPS integration (with fallback)
│   ├── attribution.py        # RandomForest + Ridge attribution engine
│   ├── simulator.py          # Physics-informed recovery simulator
│   └── visualization.py     # All Plotly + Folium chart builders
└── README.md
```

---

## Design System

| Token | Value |
|---|---|
| Primary Blue | `#38b6ff` |
| Primary Green | `#a6d16c` |
| Background | `#F8F9FA` |
| Sidebar Dark | `#1E2A44` |
| Accent Light Blue | `#CAF0F8` |
| Headings | Montserrat Bold |
| Body | Inter |

---

## Data Sources

- **Sentinel-1 InSAR** — Global Land Subsidence Probability Dataset (Herrera-García et al., 2021) via GEE
- **CHIRPS** — Climate Hazards Group InfraRed Precipitation with Station data (UCSB)
- **CGWB 2024** — Dynamic Ground Water Resources of India Assessment
- **CGWA** — Guidelines for issuance of NOC to industries
- **Rajasthan GW Act 2024** — Act No. 20 of 2025, Government of Rajasthan

---

## Policy Alignment

- ✅ Rajasthan Ground Water (Conservation and Management) Authority Act, 2024
- ✅ CGWB Dynamic Ground Water Resources Assessment 2024
- ✅ CGWA NOC Guidelines for Industries
- ✅ UN SDG 6 (Clean Water), SDG 13 (Climate Action)

---

*Built with ❤️ by Team Cupcakes for SmartEarth 2026*
