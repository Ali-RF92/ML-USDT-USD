## About Dataset (https://www.kaggle.com/datasets/alifarajnia/tether-usd-5ydaily)

Use this in your notebook:

This dataset contains historical daily price data of Tether (USDT), a stable cryptocurrency pegged to the US dollar.

It includes key financial indicators such as opening price, closing price, highest and lowest prices, and trading volume over a 5-year period.

The dataset is used to analyze price stability, trends, and to build predictive models using time-series data.

## Project Description 

Use this version 

This project analyzes historical daily price data of Tether (USDT) over a 5-year period.

The dataset includes features such as open, high, low, close prices, and trading volume. Using Python and machine learning techniques, the data is processed into time-window sequences to predict future price movements.

The project involves data cleaning, handling missing values, feature preparation, and building a regression model for time-series prediction.

## Technical Description 

The dataset is structured as time-series financial data, where each row represents a daily record.

A sliding window approach is used to transform the data into supervised learning format, where previous time steps are used as input features (X) and the next value is used as the target (y).

Missing values are handled during preprocessing to ensure compatibility with machine learning models such as Linear Regression.
