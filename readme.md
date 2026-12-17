# Bitcoin Price Prediction with ARIMA and LSTM

A comparison of two ways to forecast Bitcoin prices: ARIMA, a classical statistical model, and LSTM, a recurrent neural network. Each model has its own Jupyter notebook. Both are scored with the same four error metrics and plotted against the actual price for 2023. On this data, ARIMA was more accurate than LSTM.

## Contents

- [Objectives](#objectives)
- [Results](#results)
- [Models](#models)
- [Evaluation](#evaluation)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [How to run](#how-to-run)
- [Notes](#notes)
- [Contact](#contact)

## Objectives

- Forecast Bitcoin prices with ARIMA and with LSTM.
- Compare a statistical model and a deep learning model on the same time series.
- Measure accuracy and look at how each forecast behaves.
- Find conditions where a classical model beats a neural network.

## Results

### ARIMA

![ARIMA predicted and actual Bitcoin price, 2023](images/Arima_graph.png)

The predicted line stays close to the actual price all year, including the sharp rise in November and December.

### LSTM

![LSTM predicted and actual Bitcoin price, 2023](images/LSTM_graph.png)

The predicted line is smoother and sits below the actual price on most days. The gap is widest during the November and December rally.

### Reading the two graphs

- ARIMA tracks the actual price more closely than LSTM does.
- In both graphs the predicted line follows the actual line with a delay of about a day. The error metrics are therefore a better basis for comparing the models than the graphs alone.
- A simpler model beat a more complex one here. No model wins on every time series, and the best choice depends on how the data behaves.

## Models

ARIMA module:
1. Checks the series for stationarity.
2. Applies differencing and tunes the parameters.
3. Builds an ARIMA(p, d, q) model.
4. Generates forecasts of future Bitcoin prices.
5. Scores the forecasts with error metrics.

LSTM module:
1. Normalizes the data and builds input sequences.
2. Builds a Long Short-Term Memory network.
3. Trains it on the temporal patterns in Bitcoin prices.
4. Generates multi-step forecasts.
5. Scores the forecasts against actual prices.

| | ARIMA | LSTM |
|---|---|---|
| Type | Statistical model | Deep learning sequence model |
| Works best on | Stationary data with structured patterns | Complex, nonlinear and non-stationary data |
| Strengths | Interpretable parameters, handles linear trends and seasonality, low computational cost | Learns long-term dependencies, handles nonlinear patterns, needs little manual feature engineering |
| Limitations | Struggles with nonlinear patterns, sensitive to sudden shocks and outliers | Computationally heavy, needs careful tuning and regularization, harder to interpret |

## Evaluation

Both models are scored on predicted against actual Bitcoin prices with four regression metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

## Tech stack

| Area | Tools |
|---|---|
| Language | Python 3 |
| Data | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| ARIMA | Statsmodels |
| LSTM | TensorFlow and Keras |
| Environment | Jupyter Notebook, Git and GitHub |

## Project structure

```
bitcoin-price-prediction/
├── notebooks/
│   ├── ARIMA.ipynb
│   └── LSTM.ipynb
├── images/
│   ├── Arima_graph.png
│   └── LSTM_graph.png
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run

1. Install the dependencies with `pip install -r requirements.txt`.
2. Open `notebooks/ARIMA.ipynb` and `notebooks/LSTM.ipynb` in Jupyter.
3. Run all cells in order. Each notebook draws its own predicted against actual graph.

## Notes

- The results cover Bitcoin over the period shown in the graphs. They do not show how the models behave on other assets or other periods.
- This project is a study of forecasting methods and is not investment advice.

## Contact

Atharv Dhole

- LinkedIn: https://www.linkedin.com/in/atharv-dhole/
- Email: atharvdhole22@gmail.com
