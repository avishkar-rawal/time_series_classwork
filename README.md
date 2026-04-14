# Time Series Analysis Class Tutorial

Welcome to this beginner-friendly tutorial on Time Series Analysis! 

This repository contains the coursework and hands-on code for our Time Series class.

## Project Overview

In this tutorial, we analyze the daily maximum temperature data. The included Jupyter Notebook (`daily_temperature.ipynb`) walks through the complete time series forecasting workflow step-by-step.

### Key Steps Covered:
1. **Plot the Series**: Visualizing the original data to understand its shape.
2. **Understand Seasonality & Trend**: Breaking down the data to see underlying patterns using `seasonal_decompose`.
3. **Exponential Smoothing**: Trying out basic smoothing techniques to reduce noise.
4. **Holt Winters Forecasting**: Forecasting future values using trend and seasonality.
5. **Differencing**: Stabilizing the data (making it stationary) using direct and seasonal differencing.
6. **ACF & PACF**: Plotting Autocorrelation and Partial Autocorrelation to figure out model parameters.
7. **Fit the Model**: Building a base ARIMA model.
8. **Residual Analysis**: Checking the model's errors to ensure it's reliable.
9. **Forecasting**: Predicting the next 30 days of temperatures.

## Data Files
- `data/daily-max-temperatures.csv`: The main dataset used in this analysis.
- `data/daily-total-female-births.csv`
- `data/monthly-car-sales.csv`
- `data/monthly-robberies.csv`

## Libraries Used
Make sure you have the following Python libraries installed:
- `pandas`: For data manipulation and reading CSV files.
- `matplotlib` & `seaborn`: For plotting and visualizations.
- `statsmodels`: For time series modeling (ARIMA, Holt-Winters, Seasonal Decompose, ACF/PACF).
- `scipy` & `numpy`: For statistical calculations and numerical operations.

## How to Run

1. **Open your Terminal / Command Prompt**.
2. **Install the required libraries**:
   You can install the dependencies using `pip`:
   ```bash
   pip install pandas matplotlib seaborn statsmodels scipy numpy
   ```
3. **Open the Notebook**:
   - Open this folder in **VS Code** (or run `jupyter notebook` in your terminal).
   - Open `daily_temperature.ipynb`.
   - Select your Python environment/kernel in the top right.
   - Run the cells from top to bottom!

Feel free to navigate through the notebook and experiment with the code to see how each step works!