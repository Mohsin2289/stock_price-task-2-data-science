# Stock Price Predictor (LSTM)

A deep learning model that predicts the next day's stock closing price using LSTM (Long Short-Term Memory) neural networks.

## What It Does
- Takes the last 60 days of stock price data as input
- Predicts the next day's closing price
- Visualizes actual vs predicted prices on a chart

## Model
- **Architecture:** LSTM neural network
- **Input:** 60-day window with 5 features
- **Output:** Predicted next-day closing price
- **Example prediction:** $243.21

## Tech Stack
- Python
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib
- Scikit-learn

## Dataset
- Source: Kaggle
- Stock price historical data (OHLCV format)

## Results
The model closely tracks actual price trends as shown in the prediction chart.

![Stock Price Prediction](prediction_chart.png)

## How to Run
1. Clone the repo
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebook: `Task2_Stock_Price_Prediction.ipynb`
4. Run all cells
