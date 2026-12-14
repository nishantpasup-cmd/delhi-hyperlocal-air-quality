# Delhi Hyperlocal PM2.5 Prediction Using Machine Learning

### Geospatial Analysis | Air Quality Modelling | Random Forest | Python

## 1. Project Overview

Air pollution monitoring stations are distributed unevenly across Delhi. Consequently, pollution measurements are not available at every geographical location.

This project explores how machine learning and geospatial analysis can be used to estimate PM2.5 concentrations at locations between existing monitoring stations.

The project combines historical air-quality observations, geographical coordinates, meteorological variables and spatial interpolation techniques to investigate pollution patterns across Delhi.

## 2. Problem Statement

**How can we estimate PM2.5 concentrations at locations in Delhi where no air-quality monitoring station is available?**

The objective is to investigate whether geographical, temporal and weather-related information can help estimate pollution levels beyond the locations of existing monitoring stations.

## 3. Project Objectives

- Analyse historical PM2.5 observations from Delhi monitoring stations.
- Explore geographical and temporal pollution patterns.
- Implement Inverse Distance Weighting (IDW) interpolation.
- Develop and compare multiple machine-learning models.
- Integrate meteorological variables to improve predictions.
- Evaluate model generalisation to monitoring stations excluded from training.
- Generate a geographical PM2.5 prediction map.

## 4. Technologies Used

| Category | Tools |
|---|---|
| Programming | Python |
| Data analysis | Pandas, NumPy |
| Visualisation | Matplotlib |
| Machine learning | Scikit-learn, Random Forest |
| Geospatial analysis | Folium, Haversine distance |
| Weather data | Open-Meteo Historical Weather API |
| Development | Google Colab |

## 5. Methodology

### Phase 1: Data Collection and Preparation

- Filtered historical air-quality observations for Delhi.
- Identified monitoring stations and their geographical coordinates.
- Examined missing values and pollutant distributions.
- Analysed temporal patterns in PM2.5 concentrations.

### Phase 2: Geospatial Analysis

- Mapped monitoring stations across Delhi.
- Calculated geographical distances between stations using the Haversine formula.
- Identified nearest monitoring stations.
- Explored spatial PM2.5 distributions.

### Phase 3: Spatial Interpolation

Implemented Inverse Distance Weighting (IDW) to estimate PM2.5 concentrations based on the distance between monitoring stations.

Different distance-weighting powers were evaluated to understand their influence on interpolation performance.

### Phase 4: Machine Learning Models

Three Random Forest models were developed:

**Model 1: Pollutant-Informed Random Forest**

Used geographical, temporal and other pollutant measurements to predict PM2.5.

**Model 2: Spatial-Temporal Random Forest**

Used geographical coordinates and temporal features to estimate PM2.5 concentrations.

**Model 3: Weather-Enhanced Random Forest**

Integrated meteorological variables, including:

- Temperature
- Relative humidity
- Precipitation
- Wind speed
- Wind direction
- Atmospheric pressure
- Cloud cover

The objective was to investigate whether weather information improves spatial-temporal PM2.5 estimation.

### Phase 5: Model Validation

A chronological train-test evaluation was conducted for model comparison.

Additionally, Leave-One-Station-Out validation was implemented. In this approach, one monitoring station was excluded from training, and the trained model was evaluated on observations from that station.

This allowed us to investigate how well the model generalises to monitoring locations not represented during training.

### Phase 6: Spatial Prediction Mapping

A geographical grid containing 2,500 prediction points was generated across the study area's monitoring-station coordinate bounds.

The final weather-enhanced model was used to estimate PM2.5 concentrations at these locations.

A spatial coverage analysis was also performed using the distance to the nearest monitoring station.

## 6. Model Performance

The chronological test-set results are presented below.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Pollutant-Informed RF | 19.27 | 30.47 | 0.868 |
| Spatial-Temporal RF | 47.15 | 69.25 | 0.319 |
| Weather-Enhanced RF | 38.84 | 57.21 | 0.535 |
| IDW | 14.15 | 16.91 | -0.199 |

*Note: The IDW results come from a separate station-average interpolation experiment. They are not directly comparable with the daily machine-learning test results.*

### Key Findings

- The pollutant-informed model achieved the strongest chronological test performance, but requires other pollutant measurements as inputs.
- Integrating weather variables improved the spatial-temporal model.
- The weather-enhanced model achieved an R² of 0.535 compared with 0.319 for the basic spatial-temporal model.

## 7. Unseen-Station Validation

The weather-enhanced model was evaluated using Leave-One-Station-Out validation across 37 monitoring stations.

| Metric | Result |
|---|---:|
| Average MAE | 22.65 µg/m³ |
| Average RMSE | 35.51 µg/m³ |
| Average R² | 0.80 |

The results indicate promising generalisation across held-out monitoring stations.

However, the validation is not a completely independent future-location test: observations from other stations on the same dates can remain in the training data.

## 8. Visualisations

The project generated the following visual outputs:

- Delhi monitoring-station distribution map.
- Historical PM2.5 spatial distribution.
- IDW interpolation map.
- Actual versus predicted PM2.5 comparison.
- Feature importance analysis.
- Delhi-wide PM2.5 prediction grid.
- Spatial coverage and nearest-station distance map.

*Add the generated images to the repository's outputs/ folder and embed the final maps here.*

Example:

```markdown
![Delhi PM2.5 Prediction Map](outputs/delhi_prediction_map.png)
```

## 9. Limitations

- Weather observations were obtained from a single central Delhi coordinate and applied across monitoring stations.
- Monitoring-station coordinates are approximate.
- The model uses daily observations rather than high-resolution hourly measurements.
- Satellite aerosol optical depth and traffic-density information were not incorporated.
- Prediction reliability may vary in locations with limited monitoring coverage.
- The spatial prediction surface may contain artefacts and should not be interpreted as verified ground-level pollution measurements.

## 10. Future Improvements

Potential extensions include:

- Integrating satellite-derived Aerosol Optical Depth (AOD).
- Incorporating traffic density and road-network information.
- Using higher-resolution meteorological data.
- Integrating additional ground-level sensor measurements.
- Evaluating XGBoost and LightGBM.
- Developing ensemble and spatiotemporal models.
- Performing stricter spatial and temporal validation.
- Estimating prediction uncertainty.

## 11. Conclusion

This project demonstrates how geospatial analysis and machine learning can be combined to investigate urban air-quality patterns.

By integrating historical pollution observations, geographical information and meteorological variables, the project explores the potential of estimating PM2.5 concentrations beyond existing monitoring locations.

The work provides a foundation for further research into data-driven environmental monitoring and spatial air-quality estimation.

## 12. Repository Structure

```text
Delhi-Hyperlocal-PM2.5-Prediction/
│
├── README.md
├── notebooks/
│   └── Delhi_PM25_Prediction.ipynb
│
├── data/
│   └── README.md
│
├── outputs/
│   ├── station_map.png
│   ├── idw_map.png
│   ├── delhi_prediction_map.png
│   └── spatial_coverage_map.png
│
└── requirements.txt
```

## 13. Author

Developed as an applied project exploring the intersection of machine learning, geospatial analytics and environmental monitoring.
