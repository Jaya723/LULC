# LULC

# 🛰️ Chandigarh Change Detection Dashboard

A Streamlit web application for visualizing and analyzing Land Use Land Cover (LULC) change detection in Greater Chandigarh using PlanetScope satellite imagery (2016–2025).

## Features

- 📊 **Model Results Dashboard** — SNUNet-ECAM vs BiUNet-Dense metrics comparison
- 🗺️ **LULC Classification Viewer** — Upload and visualize classified TIF maps
- 🔄 **Change Detection Maps** — Binary change prediction visualization
- 📤 **Upload & Run** — Upload your own files and run the pipeline
- 📈 **Training Curves** — Loss, F1, IoU, Kappa over epochs

## Models

| Model | F1-Score | IoU | Kappa |
|-------|----------|-----|-------|
| SNUNet-ECAM | 0.8390 | 0.7226 | 0.7737 |
| BiUNet-Dense | **0.8673** | **0.7657** | **0.8129** |

## Deployment — Streamlit Cloud

1. Fork/push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect your GitHub repo
4. Set main file: `app.py`
5. Deploy!

## Local Run

```bash
pip install -r requirements.txt
streamlit run app.py
```

## File Structure

```
chandigarh_cd_app/
├── app.py                  ← Main Streamlit app
├── requirements.txt        ← Dependencies
├── .streamlit/
│   └── config.toml         ← Theme config
└── README.md
```

## Study Area

- **Location**: Greater Chandigarh, India
- **Sensor**: PlanetScope (3m resolution)
- **Period**: 2016 → 2025
- **CRS**: EPSG:32643 (UTM Zone 43N)
- **Coverage**: 10,809.6 ha

## LULC Classes

- 🔴 Buildings (Class 1)
- 🟢 Vegetation (Class 2)
- 🔵 Water / River (Class 3)
