## Overview

This repository contains a Google Colab notebook for exploratory data analysis (EDA), data cleaning, and visualization on a logistics shipment dataset. Starting from **2,000 rows and 9 columns** (~140.8 KB in memory), the workflow deduplicates records, resolves missing values, and produces distribution visuals using `pandas` and `seaborn`.

### Dataset Schema
- **Identifiers & Categories (`object`):** `Shipment_ID`, `Dispatch_Month`, `Origin_Zone`, `Priority`, `Transport_Mode`, `Delivery_Status`
- **Numeric Metrics (`float64`):** `Distance_km`, `Handling_Charges`, `Weight_kg`

### Cleaning Summary
- Removed **100 duplicate rows**.
- Handled missing values across `Priority` (191), `Delivery_Status` (198), `Distance_km` (203), `Handling_Charges` (200), and `Weight_kg` (202).
- Final dataset shape: **1,900 rows × 9 columns** with **0 nulls** and **0 duplicates**.

### Visualization & Notes
- Generates a `900×500` `seaborn` strip plot (`sns.stripplot`) to inspect shipment patterns.
- Includes a note on the `seaborn` v0.14.0+ `FutureWarning` when passing `palette` without `hue` (update to `hue=...` and `legend=False` if refactoring).
