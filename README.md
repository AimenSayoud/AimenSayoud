# Aimen Sayoud

**Software, Data & Computing Engineer**  
HPC & Remote sensing & Distributed Data Engineering | Earth Observation & Geospatial ML | Full-Stack & Systems Development

I hold an **M.Sc. in High Performance Computing** (USTHB, 2025) and am completing an English-taught **M.Sc. in Geoinformation and Spatial Management** at PULS. I build CI-verified Python & R scientific pipelines, distributed analytics, offline edge computer vision systems, and production web & native apps.

---

### Projects by Track

#### Data Engineering, HPC & Applied ML
- **[plateScanner](https://github.com/AimenSayoud/plateScannerProject)** ([Interactive Showcase](https://aimensayoud.github.io/plateScannerProject/)) [![CI](https://github.com/AimenSayoud/plateScannerProject/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/plateScannerProject/actions/workflows/ci.yml) — Offline edge ALPR & cross-language parity platform for Algerian licence plates: 4-corner pose detection, INT8-quantized ONNX OCR trained on Colab T4 GPUs (`35.5% → 95.0%` exact match on unseen crops), `shared-specs` schema v4, and a 7-module zero-network Android client verified to `≤ 0.00012 px` Kotlin↔Python parity.
- **[zephyr-lakehouse](https://github.com/AimenSayoud/zephyr-lakehouse)** ([Interactive Showcase](https://aimensayoud.github.io/zephyr-lakehouse/)) [![CI](https://github.com/AimenSayoud/zephyr-lakehouse/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/zephyr-lakehouse/actions/workflows/ci.yml) — Medallion EU climate & air-quality lakehouse (PySpark, Apache Iceberg v2, dbt Star Schema with 22/22 passing data contracts, Airflow TaskFlow DAGs, Azure ADLS Gen2 Terraform).
- **[BTS_Clustering](https://github.com/AimenSayoud/BTS_Clustering)** ([Interactive Showcase](https://aimensayoud.github.io/BTS_Clustering/)) [![CI](https://github.com/AimenSayoud/BTS_Clustering/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/BTS_Clustering/actions/workflows/ci.yml) — Parallel spatial & KPI clustering pipeline on **Dask** for telecom base-station planning (M.Sc. HPC thesis: `Python`, `Dask`, `scikit-learn`, synthetic benchmarks, `pytest`).
- **[SAr-adapted](https://github.com/AimenSayoud/SAr-adapted)** ([Interactive Showcase](https://aimensayoud.github.io/SAr-adapted/)) [![CI](https://github.com/AimenSayoud/SAr-adapted/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/SAr-adapted/actions/workflows/ci.yml) — Reproducible `xarray`/`NetCDF` scientific data cube fusing satellite, meteorological (`ERA5`), and ground-sensor time series with state-space modelling, YAML configuration, `pytest`, and `Ruff`.
- **[meridian-agent](https://github.com/AimenSayoud/meridian-agent)** ([Interactive Showcase](https://aimensayoud.github.io/meridian-agent/)) [![CI](https://github.com/AimenSayoud/meridian-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/meridian-agent/actions/workflows/ci.yml) — Stateful **LangGraph** & **MCP** scientific research agent with Hybrid RAG (`BM25 + pgvector + RRF`), citation guardrails, FastAPI SSE streaming, and a 36-case MLflow eval regression gate.

#### Earth Observation, Climate & Geospatial Research
- **[swathforge](https://github.com/AimenSayoud/swathforge)** ([Interactive Showcase](https://aimensayoud.github.io/swathforge/)) [![CI](https://github.com/AimenSayoud/swathforge/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/swathforge/actions/workflows/ci.yml) — Cloud-native Sentinel-1 SAR & Sentinel-2 Optical platform (`STAC`, `COG`, `xarray/Zarr v3`, `PostGIS`, `FastAPI + TiTiler`, `Docker`, `Terraform AWS S3/IAM`).
- **[SAr-adapted (`insar-wetlands`)](https://github.com/AimenSayoud/SAr-adapted)** ([Interactive Showcase](https://aimensayoud.github.io/SAr-adapted/)) — Sentinel-1 C-band InSAR processing (`ASF HyP3`, `MintPy`, `OPERA COMPASS`) and hydrological ground-truth validation on the Rzecin floating fen.
- **[AlGis (`ALGER-3D`)](https://github.com/AimenSayoud/AlGis)** ([Interactive Showcase](https://aimensayoud.github.io/AlGis/)) [![CI](https://github.com/AimenSayoud/AlGis/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/AlGis/actions/workflows/ci.yml) — Satellite-only 2.5D/3D urban building-height reconstruction and diagnostic error benchmark (`Sentinel-2`, `ICESat-2`, `InSAR`, `EGM2008`, `CityJSON`, 18 hermetic test suites).

#### Backend, Full-Stack & Native Systems
- **[GalaxDeck](https://github.com/AimenSayoud/galaxdeck)** ([Product Website](https://galaxdeck.vercel.app) · [Releases](https://github.com/AimenSayoud/galaxdeck/releases/latest)) — Native macOS × Android Continuity & Samsung One UI 8+ DeX bridge (`Swift 6 / SwiftUI`, `Kotlin Multiplatform`, `ScreenCaptureKit`, `scrcpy 5.1`): dynamically resizable 60 FPS `H.265` DeX streaming with a floating control sidebar, zero-ADB Finder WebDAV & Wi-Fi file drop, `AudioBridge` Wi-Fi audio routing, notification/2FA autofill, and `Next.js 16` showcase.
- **[relaygrid](https://github.com/AimenSayoud/relaygrid)** ([Interactive Showcase](https://aimensayoud.github.io/relaygrid/)) [![CI](https://github.com/AimenSayoud/relaygrid/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/relaygrid/actions/workflows/ci.yml) — Idempotent asynchronous job & webhook control plane (`Django 5`, `DRF OpenAPI`, `PostgreSQL`, `Redis/Celery`, `Prometheus/Grafana`, `Kubernetes/Helm` with HPA & `kubeconform` CI).
- **[tethertone](https://github.com/AimenSayoud/tethertone)** ([Product Website](https://aimensayoud.github.io/tethertone-website/)) [![CI](https://github.com/AimenSayoud/tethertone/actions/workflows/ci.yml/badge.svg)](https://github.com/AimenSayoud/tethertone/actions/workflows/ci.yml) — Lossless, low-latency macOS-to-Android audio streaming over USB or Wi-Fi with QR pairing (`Kotlin Multiplatform`, `SwiftUI`, `ScreenCaptureKit`).
- **[Solbrim](https://github.com/AimenSayoud/solbrim-android)** ([Google Play](https://play.google.com/store/apps/details?id=dev.ocularis.app) · [Download APK](https://github.com/AimenSayoud/solbrim-android/releases/latest) · [Interactive Showcase](https://aimensayoud.github.io/solbrim/) · [Web Repo](https://github.com/AimenSayoud/solbrim)) — 100% offline-first Android digital wellbeing & eye-care app (zero `INTERNET` permission): 8-module Kotlin Multiplatform architecture, 20-20-20 rest engine, dynamically scoped `AccessibilityService` app/website blocking with strict locks, Dynamic Island attention pill, procedural `AudioTrack` focus soundscapes, and habit commitments + `Next.js 16` / `React 19` showcase.

---

### Core Stack

- **Data, HPC & ML:** `Python`, `R`, `Dask`, `Apache Spark`, `SQL`, `xarray`, `NetCDF/HDF5`, `Pandas`, `NumPy`, `SciPy`, `PyTorch`, `ONNX Runtime`, `OpenCV`, `scikit-learn`, `MPI`, `OpenMP`, `CUDA`
- **Backend, Web & Systems:** `FastAPI`, `Pydantic`, `PostgreSQL/PostGIS`, `TypeScript`, `React`, `Next.js`, `Node.js`, `Kotlin / KMP`, `SwiftUI`, `Docker`, `pytest`, `Ruff`, `GitHub Actions`
- **Earth Observation & GIS:** Sentinel-1 SAR/InSAR, `OPERA COMPASS (ISCE3)`, `MintPy`, `GDAL`, `Rasterio`, `GeoPandas`, `QGIS`, `ERA5`, `ICESat-2`, `CityJSON`
