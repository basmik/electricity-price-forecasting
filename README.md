# Electricity Price Forecasting

This project explores **day-ahead electricity price forecasting** in the ERCOT Houston zone, with a focus on balancing **forecasting accuracy** and **energy efficiency**.

---

## Problem

Electricity prices in deregulated markets like Texas are highly volatile, driven by demand, weather, and renewable integration.  
The challenge is to forecast **next-day settlement point prices (SPP)** accurately while keeping model training **computationally efficient**.

---

## Data

- **Source:** ERCOT (load, prices) and NOAA (weather)  
- **Period:** 2021–2024, hourly resolution  
- **Features:** load, weather, time encodings  
- **Target:** 24-hour ahead electricity price forecast

---

## Models Compared

- **Statistical:** SARIMA, SARIMA + LightGBM  
- **Deep Learning:** RNN, LSTM, CNN-LSTM, Transformer  

---

## Key Results

- **CNN-LSTM performed best overall**  
  - RMSE: 18.07  
  - MAE: 9.37  
  - Superior at capturing **price spikes** which is critical for operational planning  
- **SARIMA**: Strongest for one-day forecasts but weaker generalization  
- **Energy Efficiency:** Compound scaling reduced GPU consumption by ~12% with minimal accuracy loss  

--

## Quickstart

```bash
git clone https://github.com/basmik/electricity-price-forecasting.git
cd electricity-price-forecasting
pip install -r requirements.txt
jupyter notebook

