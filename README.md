# Air Quality Analysis Using the UCI AirQualityUCI Dataset (2004–2005)

This project analyzes the AirQualityUCI dataset, which contains hourly measurements of air pollutants and weather conditions collected in an Italian city between 2004 and 2005. The goal is to clean the raw sensor data, handle missing and invalid values, explore relationships between pollutants, study time-based patterns, and identify redundancies among the sensors.

## Dataset

The dataset includes:
- Carbon monoxide (CO)
- Nitrogen oxides (NOx, NO2)
- Ozone-related sensor values
- Benzene concentration
- Temperature (T)
- Relative humidity (RH)
- Absolute humidity (AH)

The raw data contains:
- Missing values represented as -200
- Invalid sensor readings
- Comma-based decimal formatting
- Separate Date and Time columns

## Data Cleaning Steps

- Combined Date and Time into a single DateTime column
- Removed irrelevant columns (Unnamed: 15, Unnamed: 16)
- Replaced -200 with NaN
- Converted comma decimals to floats
- Removed NMHC(GT) due to excessive missing values
- Applied linear interpolation to remaining missing values

## Exploratory Data Analysis (EDA)

The notebook includes:
- Summary statistics
- Correlation heatmap
- Time-series plots for pollutants
- Temperature and humidity trends

## Principal Component Analysis (PCA)

PCA was used to:
- Reduce dimensionality
- Identify redundant sensors
- Understand variance structure

Selected features:
- CO(GT)
- NOx(GT)
- NO2(GT)
- PT08.S5(O3)
- Temperature (T)
- Relative Humidity (RH)

## Conclusion

The project reveals:
- Strong correlations among combustion-related sensors
- Seasonal and daily pollutant patterns
- Redundant sensors that can be removed
- A clean, reduced dataset suitable for modeling or forecasting

## Project Structure

project/
│── README.md
│── notebook.ipynb
│── data/
│     └── AirQualityUCI.csv
└── images/ (optional)

## How to Run

1. Install dependencies:
   pip install pandas numpy matplotlib seaborn scikit-learn

2. Open the notebook:
   jupyter notebook

3. Run all cells in order.

## Status

Project completed and ready for submission.
