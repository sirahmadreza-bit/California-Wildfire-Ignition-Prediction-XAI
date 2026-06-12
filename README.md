# California Wildfire Ignition Prediction using Explainable AI (XAI) & Google Earth Engine

This repository features an advanced spatial-temporal machine learning pipeline designed to model and predict daily wildfire ignition risks across California (2018–May 2026). By fusing active fire remote sensing data with high-resolution atmospheric and biophysical layers, the model achieves highly accurate predictions and interprets complex ecosystem dynamics using **Explainable AI (SHAP)**.

## 📍 Project Objective
While conventional models primarily forecast wildfire propagation, predicting the exact environmental triggers for initial **ignition** introduces highly complex, non-linear challenges. This project implements an **XGBoost Classifier** to capture empirical ignition probabilities and implements **TreeSHAP** to untangle the "black box" model, providing direct interpretability of physical environmental drivers.

## 📡 Data Fusion & Pipeline Architecture
The pipeline couples high-performance geocomputing via **Google Earth Engine (GEE)** with Python's data science ecosystem:
* **Ground Truth Matrix:** Successfully extracted and combined 5,000+ high-confidence fire ignition vectors directly from **NASA’s FIRMS (MODIS C6.1 Standard Archive & Near Real-Time)**.
* **Environmental Covariates:** Each coordinates-date pair was dynamically fused with daily climate matrices from **ECMWF ERA5-Land Reanalysis** (temperature, wind vectors, soil moisture) and vegetation conditions from **MODIS NDVI**.
* **Pipeline Optimization:** Engineered a temporal-grouping batch sampling method to aggregate spatial queries sharing identical timestamps, preventing server memory overflows and accelerating GEE data extraction.

## 📊 Model Performance & XAI Insights
The framework achieved an exceptional ROC-AUC score of 0.95, demonstrating robust predictive capability.

### 1. The Soil Moisture Paradox
Through the **SHAP Beeswarm Analysis**, **Volumetric Soil Water (Layer 1)** emerged as the single most critical driver. High soil moisture depths strongly pushed SHAP values into positive ranges (increasing risk). While counter-intuitive, this captures a documented ecological mechanism in Mediterranean climates: high wet-season soil moisture drives explosive growth of fine grass/fuels. During the dry season, this massive biomass desiccates, accumulating into a highly flammable dense fuel load primed for ignition.

### 2. Physical Temperature Thresholds
The **SHAP Dependence Plots** successfully isolated a definitive physical boundary for **2m Air Temperature**. Beyond the **15°C–20°C** window, ignition risk escalates exponentially, establishing an accelerated synergy when coupled with antecedent precipitation deficits.

## 🗺️ Visual Artifacts
*(Tip: Replace or link your actual downloaded images here to show your plots!)*

* **Model Accuracy:** `roc_auc_curve.png` (AUC: 0.95)
* **Global Interpretability:** `shap_summary_plot.png`
* **Geospatial Hazard Surface:** `california_wildfire_risk_map.png`

## 🛠️ Tech Stack & Libraries
* **Geospatial & Remote Sensing:** Google Earth Engine (GEE) API, GeoPandas, Contextily, Shapely
* **Machine Learning & XAI:** XGBoost, SHAP (TreeExplainer), Scikit-Learn
* **Data Pipelines & Viz:** Pandas, NumPy, Matplotlib, OS
