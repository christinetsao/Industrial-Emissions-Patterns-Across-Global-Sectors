# Industrial Emissions Patterns Across Global Sectors

Unsupervised ML pipeline for analyzing global industrial emissions. Loads and merges Climate TRACE sector data (Power, Buildings, Fossil Fuel Operations, Manufacturing), engineers trajectory features, and applies K-Means + PCA to cluster 170+ countries by emissions profile. Includes a world choropleth map, emissions trajectory chart, and sector-region heatmap.

Note: the buildings sector uses residential onsite fuel usage as its subsector, which captures direct fuel burning in homes (gas, heating oil etc.) but not electricity consumption. Buildings' indirect emissions appear in the Power sector.

## Overview

This project uses country-level emissions data from [Climate TRACE](https://climatetrace.org) to detect patterns in industrial emissions across four sectors and 2015–2025. The goal is to identify which countries and sectors are decarbonizing, which are stagnant, and where intervention would have the most impact.

**Four clusters identified:**
- **Cluster 0 — Mid-Range, Declining:** The majority of countries (689/711); large but non-dominant emitters like Saudi Arabia, Indonesia, South Africa, and Australia
- **Cluster 1 — Massive, Declining:** China power, USA power, China manufacturing — the three largest emitters globally, all showing declining trends
- **Cluster 2 — Fossil Fuel Heavy, Stable:** Medium-large emitters with elevated methane; India, Japan, Russia, Germany, South Korea
- **Cluster 3 — Methane Intensive, Declining:** Russia and USA fossil fuel operations — distinguished by extreme methane co-emission despite declining CO₂e

## Project Structure

```
FinalProject.ipynb       # Main notebook (run top to bottom)
README.md
.gitignore
```

## Setup

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies
```bash
pip install pandas numpy scikit-learn matplotlib geopandas
```

### 3. Download the data
Download the following ZIP files from [climatetrace.org/data](https://climatetrace.org/data) and place them in the project root directory. Select **CSV by gas → CO₂e 100yr** and **CSV by gas → CH₄** for each sector.

| File | Sector | Gas |
|------|--------|-----|
| `power_CO2e100.zip` | Power | CO₂e 100yr |
| `power_CH4.zip` | Power | CH₄ |
| `buildings_CO2e100.zip` | Buildings | CO₂e 100yr |
| `buildings_CH4.zip` | Buildings | CH₄ |
| `fossil_fuel_operations_CO2e100.zip` | Fossil Fuel Operations | CO₂e 100yr |
| `fossil_fuel_operations_CH4.zip` | Fossil Fuel Operations | CH₄ |
| `manufacturing_CO2e100.zip` | Manufacturing | CO₂e 100yr |
| `manufacturing_CH4.zip` | Manufacturing | CH₄ |

> **Note:** The buildings ZIPs are version v5_6_0 while the others are v5_5_0. The notebook handles this automatically.

### 4. Run the notebook
Open `FinalProject.ipynb` in Jupyter or VS Code and run all cells top to bottom.

## Pipeline

| Part | Description |
|------|-------------|
| 1. Data Loading | Reads CSVs directly from ZIP archives using Python's zipfile library |
| 2. Data Exploration | Inspects structure, dtypes, and missing values |
| 3. Data Cleaning | Extracts year, drops empty columns, merges CO₂e and CH₄ dataframes |
| 4. Feature Engineering | Calculates mean CO₂e, mean CH₄, and emissions slope per country/sector |
| 5. Preprocessing | Removes zero-emission rows, applies StandardScaler normalization |
| 6. Cluster Selection | Elbow method + silhouette scores to determine k=4 |
| 7. K-Means Clustering | Fits final model, inspects cluster composition |
| 8. PCA Visualization | Reduces to 2D, plots cluster scatter (91.2% variance explained) |
| 9. Trajectory Chart | Average CO₂e per cluster over 2015–2025 |
| 10. World Map | Log-scale choropleth of total emissions by country |
| 11. Heatmap | Average CO₂e by continent and sector |
| 12. Insights | Key findings and decarbonization recommendations |

## Key Findings

- Emissions are highly concentrated: a handful of country/sector pairs (China power, USA power, China manufacturing) account for a disproportionate share of global industrial totals.
- All four clusters show declining or stable CO₂e trajectories from 2015–2025 — a broadly positive signal.
- Cluster 3 (Russia and USA fossil fuel operations) carries the highest near-term climate risk due to extreme methane intensity, despite declining CO₂e.
- The buildings sector is a consistently minor emitter across all regions.

## Data Source

Climate TRACE — [climatetrace.org](https://climatetrace.org)  
Free, publicly available emissions inventory built by a coalition of AI researchers, climate scientists, and NGOs.  
Primary metric: CO₂e (100-year global warming potential), 2015–2025.

## Tools

`pandas` · `numpy` · `scikit-learn` · `matplotlib` · `geopandas`
