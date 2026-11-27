# Time-series forecasting and anomaly detection

Python notebooks for forecasting time series and finding anomalies.

## Time series

| Notebook | What it does |
|---|---|
| `Time series/ARIMA_Task.ipynb` | Forecasts a sequence with ARIMA |
| `Time series/LSTM_Task.ipynb` | Forecasts the same sequence with an LSTM network |

The training sequence and the ARIMA and LSTM predictions are saved as CSV files in the
same folder.

## Anomaly detection

| Notebook | What it does |
|---|---|
| `Anomaly detection/Anomaly Detection of ECG using AutoEncoders .ipynb` | Autoencoder trained on normal ECG signals; high reconstruction error marks abnormal beats |
| `Anomaly detection/Anomaly Detection in Transactions using Python.ipynb` | Exploratory analysis and outlier detection in bank transaction amounts |

## Tools

Python, pandas, NumPy, Matplotlib, statsmodels (ARIMA), TensorFlow/Keras (LSTM, autoencoder).
