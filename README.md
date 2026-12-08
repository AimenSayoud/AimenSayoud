# Aimen Sayoud

**Software, Data & Scientific Computing Engineer**  
HPC & Distributed Data · Earth Observation & Geospatial ML · Edge Computer Vision · Full-Stack & Native Systems  
Poznań, Poland · **[Interactive Portfolio](https://aimensayoud.github.io)** · [LinkedIn](https://www.linkedin.com/in/aimen-sayoud) · [aimennsayoud@gmail.com](mailto:aimennsayoud@gmail.com)

I hold an **M.Sc. in High Performance Computing** (USTHB, 2025) and am completing an English-taught **M.Sc. in Geoinformation and Spatial Management** at Poznań University of Life Sciences (PULS). I build CI-verified Python & R scientific pipelines, distributed analytics, offline edge computer vision systems, and production web & native apps.

> **Interactive Portfolio by Role Lens:**  
> [All Systems](https://aimensayoud.github.io/) · [Earth Observation & GIS](https://aimensayoud.github.io/?track=eo) · [Applied ML & Vision](https://aimensayoud.github.io/?track=ai) · [Data & HPC](https://aimensayoud.github.io/?track=data) · [Full-Stack & Native](https://aimensayoud.github.io/?track=swe) · [Research & Publications](https://aimensayoud.github.io/?view=research)

---

### Projects by Track

#### Data Engineering, HPC & Applied ML
- **[plateScanner](https://github.com/AimenSayoud/plateScanner)** [![CI](https://github.com/AimenSayoud/plateScanner/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/plateScanner/actions/workflows/ci.yml) — Offline edge ALPR & cross-language parity platform for Algerian licence plates: 4-corner pose detection, INT8-quantized ONNX OCR trained on Colab T4 GPUs (`35.5% → 95.0%` exact match on unseen crops), `shared-specs` schema v4, and a 7-module zero-network Android client verified to `≤ 0.00012 px` Kotlin↔Python parity.
- **[BTS_Clustering](https://github.com/AimenSayoud/BTS_Clustering)** [![CI](https://github.com/AimenSayoud/BTS_Clustering/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/BTS_Clustering/actions/workflows/ci.yml) — Parallel spatial & KPI clustering pipeline on **Dask** for telecom base-station planning (M.Sc. HPC thesis: `Python`, `Dask`, `scikit-learn`, synthetic benchmarks, `pytest`).
- **[SAr-adapted](https://github.com/AimenSayoud/SAr-adapted)** [![CI](https://github.com/AimenSayoud/SAr-adapted/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/SAr-adapted/actions/workflows/ci.yml) — Reproducible `xarray`/`NetCDF` scientific data cube fusing satellite, meteorological (`ERA5`), and ground-sensor time series with state-space modelling, YAML configuration, `pytest`, and `Ruff`.

#### Earth Observation, Climate & Geospatial Research
- **[SAr-adapted (`insar-wetlands`)](https://github.com/AimenSayoud/SAr-adapted)** — Sentinel-1 C-band InSAR processing (`ASF HyP3`, `MintPy`, `OPERA COMPASS`) and hydrological ground-truth validation on the Rzecin floating fen.
- **[AlGis (`ALGER-3D`)](https://github.com/AimenSayoud/AlGis)** [![CI](https://github.com/AimenSayoud/AlGis/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/AlGis/actions/workflows/ci.yml) — Satellite-only 2.5D/3D urban building-height reconstruction and diagnostic error benchmark (`Sentinel-2`, `ICESat-2`, `InSAR`, `EGM2008`, `CityJSON`, 18 hermetic test suites).

#### Backend, Full-Stack & Native Systems
- **[tethertone](https://github.com/AimenSayoud/tethertone)** [![CI](https://github.com/AimenSayoud/tethertone/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/tethertone/actions/workflows/ci.yml) — Lossless, low-latency macOS-to-Android audio streaming over USB or Wi-Fi with QR pairing (`Kotlin Multiplatform`, `SwiftUI`, `ScreenCaptureKit`).
- **[ocularis](https://github.com/AimenSayoud/ocularis)** — Web showcase and interactive behavioral simulator for **Ocularis**, a published offline-first Android digital wellbeing app ([Google Play](https://play.google.com/store/apps/details?id=dev.ocularis.app); native Kotlin Multiplatform client + `Next.js 16`, `React 19`, `TypeScript`).
- **[RecrutementPlus_CRM_FullStack](https://github.com/AimenSayoud/RecrutementPlus_CRM_FullStack)** — Full-stack recruitment and document-processing platform (`FastAPI`, `PostgreSQL`, `Next.js`, `TypeScript`, `Docker`).

---

### Core Stack

- **Data, HPC & ML:** `Python`, `R`, `Dask`, `Apache Spark`, `SQL`, `xarray`, `NetCDF/HDF5`, `Pandas`, `NumPy`, `SciPy`, `PyTorch`, `ONNX Runtime`, `OpenCV`, `scikit-learn`, `MPI`, `OpenMP`, `CUDA`
- **Backend, Web & Systems:** `FastAPI`, `Pydantic`, `PostgreSQL/PostGIS`, `TypeScript`, `React`, `Next.js`, `Node.js`, `Kotlin / KMP`, `SwiftUI`, `Docker`, `pytest`, `Ruff`, `GitHub Actions`
- **Earth Observation & GIS:** Sentinel-1 SAR/InSAR, `OPERA COMPASS (ISCE3)`, `MintPy`, `GDAL`, `Rasterio`, `GeoPandas`, `QGIS`, `ERA5`, `ICESat-2`, `CityJSON`
