# Load Forecasting with Weather Data - Cardiff East Swales

This project forecasts electricity net demand (load) in Cardiff East Swales by combining historical load data with weather forecast data. It uses Random Forest and Linear Regression models to predict hourly net demand.

## Project Description

Accurate load forecasting is essential for efficient energy system management. This project integrates weather variables such as temperature, humidity, wind speed, and precipitation with historical electricity demand to improve forecast accuracy. Key steps include:

- Loading and resampling 5-minute interval load data to hourly averages.
- Merging load data with hourly weather forecasts from Open-Meteo.
- Creating time-based features (hour of day, day of week) and lagged load values.
- Training Random Forest and Linear Regression models.
- Evaluating models with Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).
- Comparing results against a persistence baseline.
- Visualizing actual vs predicted load and feature importances.

## Results Summary

- Random Forest MAE: ~25.8, RMSE: ~26.6.
- Linear Regression MAE: ~3.8, RMSE: ~5.0, showing superior accuracy.
- Persistence baseline MAE: ~6.6, RMSE: ~9.4.
- Hyperparameter tuning performed for Random Forest.

## How to Use

1. Clone the repository.
2. Install dependencies: pandas, scikit-learn, matplotlib, numpy.
3. Ensure the `cardiff-east_swales.csv` and `open-meteo.csv` data files are in the working directory.
4. Run the provided script or notebook to train models and visualize results.

## Files

- `load_forecasting.ipynb`: Jupyter notebook with full code and analysis.
- `cardiff-east_swales.csv`: Historic electric load data (5-minute resolution).
- `open-meteo.csv`: Hourly weather forecast data.

## Dependencies

- Python 3.x
- pandas
- scikit-learn
- matplotlib
- numpy

## Contact

For questions or feedback, please open an issue or contact me via GitHub.
## Hi there 👋

<!--
**bananbabiker/bananbabiker** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
