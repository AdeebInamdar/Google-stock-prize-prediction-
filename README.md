# 📈 Google Stock Price Prediction using RNN (LSTM)

This project demonstrates how to use a **Recurrent Neural Network (RNN)** with **Long Short-Term Memory (LSTM)** layers to predict Google stock prices based on historical data. The model is trained using time-series data and aims to forecast future stock opening prices.

---

## 🧠 Project Overview

The notebook implements a deep learning model that learns temporal dependencies in stock market data. By using 60 previous time steps (days) as input, the LSTM model predicts the stock price of the next day.

---

## 📂 Dataset

The project uses two datasets:

- **`Google_Stock_Price_Train.csv`** — Historical stock prices for model training  
- **`Google_Stock_Price_Test.csv`** — Data used for testing and validation  

Each dataset contains columns like `Date`, `Open`, `High`, `Low`, `Close`, and `Volume`. Only the **‘Open’** column is used in this project.

---

## ⚙️ Workflow

1. **Data Preprocessing**
   - Loaded and scaled stock price data using `MinMaxScaler`
   - Created training sequences of 60 time steps each

2. **Model Architecture**
   - Built a **Sequential** RNN using **Keras**
   - Added 4 stacked **LSTM** layers with 50 units each
   - Applied **Dropout (0.2)** after each layer to prevent overfitting
   - Output layer: **Dense(1)** for single value prediction

3. **Model Training**
   - Optimizer: `adam`  
   - Loss Function: `mean_squared_error`  
   - Trained for **100 epochs** with batch size **32**

4. **Prediction & Visualization**
   - Tested on unseen data (2020 stock prices)
   - Visualized **Real vs Predicted Google Stock Prices** using Matplotlib

---

## 📊 Results

The LSTM model successfully captures the general trend of Google’s stock prices. The plot shows a close alignment between real and predicted values, demonstrating the model’s capability in short-term trend forecasting.

---

## 🧰 Dependencies

Make sure the following Python libraries are installed:

```bash
pip install numpy pandas matplotlib scikit-learn keras tensorflow
