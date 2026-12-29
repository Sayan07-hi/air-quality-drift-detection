# Weather-Aware Multivariate Data Drift Detection in Indian Air-Quality Data

## Project Overview

Air quality is influenced by several environmental factors, including temperature, relative humidity, rainfall, wind speed and seasonal variations. These factors can cause changes in pollutant concentrations and their underlying statistical patterns over time.

This project aims to investigate **data drift in air-quality observations across selected Indian cities** and examine how meteorological conditions relate to the detected changes.

Using historical air-quality and weather datasets, the project will explore statistical and streaming-based drift detection techniques to identify changes in pollutant distributions, analyse pollutant–weather relationships and investigate possible environmental explanations for observed variations.

The primary focus is on **PM2.5**, alongside other available pollutants and meteorological parameters.

## Research Objectives

- Analyse historical air-quality patterns across selected Indian cities in India.
- Examine relationships between air pollutants and meteorological variables.
- Detect changes in individual and multivariate data distributions over time.
- Investigate whether detected changes coincide with seasonal or meteorological variations.
- Identify possible data-quality abnormalities, such as missing observations and unusual readings.
- Evaluate drift detection methods using historical data and controlled drift simulations.

## Parameters Under Consideration

**Air-quality parameters**
- PM2.5
- PM10
- NO₂
- NOx
- SO₂
- CO

**Meteorological parameters**
- Temperature
- Relative Humidity
- Rainfall / Precipitation
- Wind Speed
- Wind Direction

*The final selection will depend on data availability and consistency across monitoring stations.*

## Proposed Methodology

1. **Data Collection:** Obtain historical air-quality observations and corresponding meteorological data for selected Indian locations.
2. **Data Preprocessing:** Handle missing values, duplicates, timestamps, inconsistent measurements and data alignment.
3. **Exploratory Data Analysis:** Study pollutant distributions, seasonal patterns and pollutant–weather correlations.
4. **Reference Baseline:** Establish historical data distributions for comparison with subsequent observation windows.
5. **Drift Detection:** Explore statistical and streaming-based techniques, including:
   - Kolmogorov–Smirnov (KS) Test
   - Maximum Mean Discrepancy (MMD)
   - ADWIN
6. **Environmental Context Analysis:** Examine whether detected changes coincide with variations in weather conditions or seasonal patterns.
7. **Evaluation:** Assess detection delay, false alarms and computational overhead using controlled drift scenarios.

## Datasets

The original datasets are hosted on Google Drive because of their large file sizes.

**[Access Research Datasets – Google Drive](PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE)**

The datasets currently under consideration include:

1. **Indian Air Quality Data (2010–2023):** Historical air-quality observations from Indian monitoring stations.
2. **Weather and Air Quality Dataset:** Meteorological and air-quality observations for supplementary analysis.

Dataset coverage, station availability, temporal consistency and variable availability will be examined before finalising the experimental data.

## Repository Structure

```text
air-quality-drift-detection/
│
├── datasets/
│   └── README.md
│
├── notebooks/
│   └── Exploratory data analysis and experiments
│
├── src/
│   └── Data processing and drift detection code
│
├── results/
│   └── Graphs, visualisations and experimental results
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies Under Consideration

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Drift Detection:** River and other relevant statistical tools
- **Development Environment:** Jupyter Notebook, Visual Studio Code
- **Version Control:** Git and GitHub

## Expected Outcomes

- A comparative analysis of selected data drift detection techniques.
- Identification of temporal changes in air-quality data.
- Analysis of relationships between pollutant variations and meteorological conditions.
- Evaluation of drift detection performance under controlled scenarios.
- A research-oriented prototype for weather-aware air-quality data monitoring.

## Project Status

<em>Research and development in progress.</em>

The project is currently in the dataset preparation and exploratory research phase. The methodology, selected locations, parameters and detection techniques may be refined as the research progresses.

## Team Collaboration

This repository will maintain the project's source code, Jupyter notebooks, documentation, experiments and results.

Large datasets are maintained separately on Google Drive and linked above.

---

**Research Area:** Machine Learning, Data Drift Detection, Environmental Data Analysis and MLOps.