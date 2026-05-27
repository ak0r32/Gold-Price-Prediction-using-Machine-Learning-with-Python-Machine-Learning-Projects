# 🪙 Gold Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts the price of gold (GLD) using machine learning techniques. It uses financial market indicators like stock index, oil price, silver price, and currency exchange rate to train a **Random Forest Regressor model**.

---

## 📊 Dataset Information

The dataset contains the following features:

* **Date** – Historical date of records
* **SPX** – S&P 500 Index value
* **GLD** – Gold ETF price (Target variable)
* **USO** – Crude Oil ETF price
* **SLV** – Silver ETF price
* **EUR/USD** – Currency exchange rate

---

## 🎯 Objective

To build a regression model that accurately predicts the **Gold Price (GLD)** based on other financial indicators.

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🧠 Machine Learning Model

* Algorithm: **Random Forest Regressor**
* Train-Test Split: 80-20
* Evaluation Metrics:

  * R² Score
  * Mean Squared Error (MSE)

---

## 🚀 Project Workflow

1. Load dataset
2. Data cleaning (handle missing values & column names)
3. Exploratory Data Analysis (EDA)
4. Correlation heatmap visualization
5. Feature selection
6. Train-test split
7. Model training
8. Prediction
9. Model evaluation

---

## 📌 How to Run the Project

### 1. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 2. Run Python script

```bash
python gold_price_prediction.py
```

---

## 📈 Model Performance

* Training Accuracy: ~High (varies with dataset)
* Testing Accuracy: Strong performance using Random Forest

---

## 📊 Visualization

* Correlation heatmap
* Actual vs Predicted price graph
* Feature importance (optional improvement)

---

## 💡 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Deep Learning model (LSTM for time series)
* Deploy using Flask / FastAPI
* Real-time prediction system

---

## 👨‍💻 Author
Aniket Kumar
Machine Learning Enthusiast

---

## 📌 Note

This project is for educational purposes and demonstrates regression modeling using financial data.
