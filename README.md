# Spatial Analysis of Socioeconomic Inequalities in Italy

[![R](https://img.shields.io/badge/Language-R-276DC3?logo=r&logoColor=white)](https://www.r-project.org/)
[![Study area](https://img.shields.io/badge/Study%20area-Italy%20NUTS%202-1F4D46)](#study-area-and-data)
[![Data](https://img.shields.io/badge/Data-Eurostat%20%7C%20ISTAT-6B7F79)](#data-sources)

## Overview

This repository contains the complete workflow for a university final project on the spatial distribution of socioeconomic vulnerability across Italian regions.

The analysis focuses on the **risk of poverty or social exclusion (AROPE)** and investigates whether regional differences form statistically significant spatial patterns. It combines exploratory spatial data analysis, global and local spatial autocorrelation statistics, and classical and spatial regression models.

The project is designed to make the analytical process transparent and reproducible by providing the data, R scripts, model outputs, maps, tables, and final project documents.

## Research questions

1. Does AROPE exhibit significant spatial autocorrelation across Italian NUTS 2 regions?
2. Which socioeconomic indicators are most strongly associated with its regional distribution?
3. Do spatial regression models improve model fit relative to a standard OLS specification?

## Study area and data

The dataset contains **21 Italian NUTS 2 territorial units**. The Autonomous Provinces of Bolzano/Bozen and Trento are treated separately, consistently with the source data.

| Role | Indicator | Reference year |
|---|---|---:|
| Response | Risk of poverty or social exclusion (AROPE) | 2024 |
| Economic development | GDP per capita | 2024 |
| Labour market | Unemployment rate | 2024 |
| Labour market | Employment rate, ages 25–34 | 2024 |
| Human capital | Population with tertiary education, ages 25–34 | 2024 |
| Innovation | Gross domestic expenditure on R&D as a percentage of GDP | 2023 |

### Data sources

- **Eurostat**: regional socioeconomic indicators
- **ISTAT**: administrative cartography used for the spatial analysis and visualisations

## Methodology

The analytical workflow consists of five stages:

1. **Exploratory data analysis**
   - descriptive statistics
   - choropleth maps
   - Pearson correlation analysis

2. **Spatial weights matrix**
   - k-nearest neighbours specification
   - `k = 4`
   - row-standardised spatial weights

3. **Global spatial autocorrelation**
   - Moran's I
   - Geary's C

4. **Local spatial analysis**
   - Local Indicators of Spatial Association (LISA)
   - Getis–Ord Gi* hot-spot analysis

5. **Regression modelling**
   - Ordinary Least Squares (OLS)
   - Spatial Autoregressive Model (SAR)
   - Spatial Error Model (SEM)
   - comparison through AIC and BIC
   - Moran's I diagnostic test on model residuals

## Main findings

- AROPE shows **strong positive spatial autocorrelation**: Moran's I = **0.697**, with **p < 0.001**.
- Youth employment is strongly and negatively correlated with AROPE: **r = -0.965**.
- Unemployment is strongly and positively correlated with AROPE: **r = 0.951**.
- GDP per capita is negatively correlated with AROPE: **r = -0.819**.
- In the OLS model, youth employment is the clearest statistically significant predictor: **β = -0.726**, **p = 0.006**.
- The SEM specification provides the best relative fit according to AIC and BIC:
  - SEM AIC: **110.206**
  - OLS AIC: **115.630**
  - SAR AIC: **117.413**
- Residual Moran tests are not significant for OLS, SAR, or SEM, indicating no remaining statistically detectable spatial autocorrelation in the residuals.
- Local spatial statistics highlight a persistent territorial divide: higher socioeconomic vulnerability is concentrated in Southern Italy, while stronger economic conditions are concentrated in the North and North-East.

These results describe statistical associations and spatial structures; they should not be interpreted as causal effects.

## Repository structure

```text
.
├── README.md          # Project documentation
├── data.zip           # Data used in the analysis
├── scripts.zip        # R scripts and analytical workflow
├── outputs.zip        # Tables, maps, diagnostics, and model outputs
└── project files      # Final report and supplementary documents
```

## Reproducing the analysis

1. Clone or download this repository.
2. Extract `data.zip`, `scripts.zip`, and `outputs.zip`.
3. Keep the extracted folders in the same project directory.
4. Open the main R script contained in the scripts folder.
5. Update local file paths if required.
6. Run the workflow to reproduce the descriptive analysis, maps, spatial tests, local clusters, and regression models.

The supplied outputs allow the reported results to be checked even without rerunning the complete analysis.

## Limitations

- The analysis is based on only 21 regional observations.
- Regional aggregation can conceal substantial within-region variation.
- The study is primarily cross-sectional and does not model temporal dynamics.
- The R&D indicator refers to 2023, whereas the remaining variables refer to 2024.
- Model results should be interpreted as exploratory and associational.

## Possible extensions

Future work could extend the analysis by:

- using provincial or municipal data where sufficiently complete and comparable indicators are available;
- introducing a panel or longitudinal structure;
- evaluating alternative spatial-weight specifications;
- testing spatial heterogeneity and geographically varying relationships.

## Author

**Giulio Aiello**  
Statistics for Data Analysis  
University of Palermo

## Academic context

Final project developed for the course **Datos Espaciales**, focusing on spatial statistics, regional inequality, and reproducible data analysis.
