# Nuzvid Multi-Year LULC & Mango Orchard Classification (2021–2025)

## Overview

This repository contains a multi-year Land Use / Land Cover (LULC) and mango orchard classification pipeline for the **Nuzvid region in Andhra Pradesh, India** spanning **2021–2025**. Using multi-seasonal Sentinel-2 Level-2A optical imagery, spectral indices, and GLCM texture features, the workflow classifies three primary land-cover classes—**Mango orchard**, **Seasonal cropland**, and **Built-up land**—and evaluates spatial generalization using **Leave-One-Mandal-Out (LOMO)** cross-validation with an XGBoost classifier.

---

## Study Area

- **Region:** Nuzvid region, Andhra Pradesh, India
- **Mandals Covered:** **Nuzvid**, **Musunuru**, and **Agiripalli**
- **Geographic Bounding Box:**
  - **Longitude:** `80.6625°E` to `81.0375°E`
  - **Latitude:** `16.6500°N` to `16.9200°N`
- **Temporal Coverage:** 2021–2025 across three phenological seasons per year:
  - `JanMar` (January–March)
  - `AprJun` (April–June)
  - `SepNov` (September–November)

Sample points are assigned to Nuzvid, Musunuru, or Agiripalli using longitude/latitude spatial rules, and study-area maps are rendered in Web Mercator (`EPSG:3857`) over an **Esri World Imagery** basemap.

---

## Datasets & Sensors

- **Satellite Collection:** `COPERNICUS/S2_SR_HARMONIZED` (Harmonized Sentinel-2 Level-2A Surface Reflectance) via Google Earth Engine (`earthengine-api`)
- **Spatial Resolution:** 10 m (reflectance scaled by `/ 10000`)
- **Cloud & Cirrus Masking:** Sentinel-2 `QA60` bitmask (bit 10 for opaque clouds and bit 11 for cirrus)
- **Annual Sample Datasets:** Five balanced annual CSV files (`Nuzvid_LULC_2021_Balanced_1500.csv` through `Nuzvid_LULC_2025_Balanced_1500.csv`), each containing **1,500** sample records (**7,500** total annual records across 2021–2025; note: raw CSVs are not committed to the repository)
- **Target Classes (`label_3class`):**
  - `0` — Mango orchard
  - `1` — Seasonal cropland
  - `2` — Built-up land
- **Site ID Normalization:** Permanent site identifiers are standardized across years (`HS_*` → `BUILT_*`, `BL_*` → `FALLOW_*`, `SC_*` → `CROP_*`, `MG_*` → `MANGO_*`).

---

## Features & Spectral Indices

The model uses **42 seasonal features** (**14 features × 3 seasons**, named `{season}_{feature}`, e.g., `JanMar_NDVI`, `SepNov_GLCM_Contrast`):

| Category | Features |
| :--- | :--- |
| **Spectral Bands (6)** | `B2`, `B3`, `B4`, `B5`, `B8`, `B11` |
| **Spectral Indices (5)** | `NDVI`, `EVI`, `NDRE`, `NDBI`, `BSI` |
| **GLCM Texture Features (3)** | `GLCM_Contrast`, `GLCM_Ent`, `GLCM_Var` |

---

## Methodology & Pipeline

1. **Environment Setup:** Import geospatial, Earth Engine, machine learning, and visualization libraries with `SEED = 42` for reproducibility.
2. **Earth Engine Query & Cloud Masking:** Initialize Google Earth Engine, apply `QA60` cloud/cirrus masking to `COPERNICUS/S2_SR_HARMONIZED`, and query valid Sentinel-2 scene counts over the sample coordinates.
3. **Data Ingestion & Harmonization:** Load the 5 annual balanced CSV datasets (2021–2025), normalize permanent site IDs, assign the 3-class target (`label_3class`), and attach `year` and `lat`/`lon` coordinates.
4. **Mandal Assignment:** Assign each sample point to `Nuzvid`, `Musunuru`, or `Agiripalli` using coordinate-based spatial rules.
5. **Feature Matrix Construction:** Assemble the 7,500 annual records with 42 seasonal spectral band, index, and GLCM texture features.
6. **Spatial Cross-Validation (LOMO CV):** Train and evaluate `XGBClassifier` (`n_estimators=300`, `max_depth=6`, `learning_rate=0.05`, `subsample=0.8`, `random_state=42`, `eval_metric='mlogloss'`) by holding out one mandal at a time (`Nuzvid`, `Agiripalli`, `Musunuru`) and computing **Overall Accuracy** and **Cohen's Kappa**.
7. **Study Area Visualization:** Reproject sample points to Web Mercator and generate `fig1_study_area_map.png` over an Esri World Imagery basemap.

---

## Results & Outputs

### Leave-One-Mandal-Out (LOMO) Cross-Validation Performance

| Held-Out Mandal | Overall Accuracy | Cohen's Kappa |
| :--- | :---: | :---: |
| **Nuzvid** | 87.47% | 0.8121 |
| **Agiripalli** | 88.17% | 0.8219 |
| **Musunuru** | 88.99% | 0.8346 |

### Additional Outputs & Figures
- **Earth Engine 2021 Scene Availability:** 37 median valid Sentinel-2 scenes (31 minimum valid scenes) across the coordinate set.
- **Generated Figure:** `fig1_study_area_map.png` (study area map with Esri World Imagery basemap).
- **Referenced Figures:** `fig1_study_area_map_genuine.png`, `fig3_confusion_matrices.png`, `fig4_shap_analysis.png`, `fig5_interannual_transfer.png` (referenced in notebook metadata/workflow).

---

## Repository Structure

```text
lulc-mango-orchard-ap/
├── LICENSE                                      # MIT License
├── Nuzvid_MultiYear_LULC_Classification.ipynb   # Multi-year LULC & LOMO CV notebook (see commit 15aa446 for full notebook source)
└── README.md                                    # Project documentation
```

> **Note:** On `main`, `Nuzvid_MultiYear_LULC_Classification.ipynb` is currently a placeholder following a file rename (`197f77c`). The full 409-line notebook source (`Untitled15.ipynb`) is preserved in commit `15aa446`.

---

## How to Run & Prerequisites

### Prerequisites
- Python 3.8+
- A Google Earth Engine account and initialized project (e.g., `ee.Authenticate()` / `ee.Initialize(...)`)
- The five annual balanced CSV files (`Nuzvid_LULC_{2021..2025}_Balanced_1500.csv`) placed in the working directory

### Required Python Libraries
```bash
pip install numpy pandas matplotlib seaborn statsmodels scipy shapely geopandas contextily scikit-learn xgboost shap torch earthengine-api
```

### Running the Notebook
1. Clone the repository:
   ```bash
   git clone https://github.com/tejdeep2006/lulc-mango-orchard-ap
   cd lulc-mango-orchard-ap
   ```
2. Authenticate with Google Earth Engine (`earthengine authenticate`).
3. Ensure the annual CSV datasets are available in the expected directory and run the notebook cells sequentially in Jupyter or Google Colab.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
