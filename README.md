
# 📈 Sales Forecasting System

## 📌 Project Overview

This project is a Machine Learning-based Sales Forecasting System developed as part of the **Future Interns Machine Learning Internship (Task 1)**.

The objective is to predict future weekly sales using historical Walmart store sales data. Accurate sales forecasting helps businesses improve inventory management, workforce planning, budgeting, and overall decision-making.

---

## 🎯 Objective

The primary goal of this project is to build a predictive model that forecasts weekly sales based on historical sales records and business-related factors such as:

- Store information
- Department
- Holiday events
- Temperature
- Fuel Price
- Consumer Price Index (CPI)
- Unemployment Rate
- Promotional Markdown values

---

## 📂 Dataset

**Dataset:** Walmart Store Sales Forecasting Dataset

The dataset contains:

- Store Details
- Department Information
- Weekly Sales
- Holiday Indicator
- Weather Data
- Economic Indicators
- Promotional Markdown Data

Target Variable:

- **Weekly_Sales**

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- VS Code
- Git
- GitHub

---

## 📁 Project Structure

```
FUTURE_ML_02/
│
├── data/
│   └── train.csv
│
├── images/
│   ├── weekly_sales_trend.png
│   ├── actual_vs_predicted.png
│   ├── feature_importance.png
│   └── forecast.png
│
├── notebooks/
│   └── Sales_Forecasting.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🧹 Data Cleaning

The following preprocessing steps were performed:

- Checked missing values
- Filled missing Markdown values with 0
- Removed duplicate records
- Converted Date column into DateTime format
- Created new time-based features

---

## ⚙️ Feature Engineering

New features created:

- Year
- Month
- Day
- Week
- Quarter

Categorical features were encoded using One-Hot Encoding.

---

## 🤖 Machine Learning Model

Model Used:

- Random Forest Regressor

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

---

## 📊 Evaluation Metrics

The model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help measure the prediction accuracy of the forecasting model.

---

## 📈 Visualizations

The project includes the following visualizations:

- Weekly Sales Trend
- Holiday Sales Comparison
- Actual vs Predicted Sales
- Feature Importance
- Forecast Visualization

These graphs help stakeholders easily understand sales patterns and predictions.

## 📸 Screenshots

### Weekly Sales Trend

![alt text](image-2.png)

### Actual vs Predicted Sales

![alt text](image-1.png)

### Feature Importance

![alt text](image-3.png)

### Forecast
![alt text](image-4.png)

---

## 💼 Business Insights

The analysis provides several useful business insights:

- Weekly sales show seasonal fluctuations.
- Holiday periods generally result in higher sales.
- Store size and department significantly influence sales.
- Promotional markdowns impact customer purchasing behavior.
- Forecasting can assist businesses in inventory planning, staffing, and budgeting.

---

## 🚀 Future Improvements

Possible enhancements include:

- Hyperparameter tuning
- XGBoost or LightGBM models
- LSTM-based Deep Learning forecasting
- Prophet Time Series Forecasting
- Interactive dashboard using Power BI or Tableau
- Real-time forecasting with live business data

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YourUsername/FUTURE_ML_02.git
```

### 2. Navigate to the project folder

```bash
cd FUTURE_ML_01
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 7. Open

```
notebooks/Sales_Forecasting.ipynb
```

### 8. Run all cells

---

## 📌 Results

The trained Random Forest Regression model successfully predicts weekly sales based on historical business data.

The project demonstrates how machine learning can support real-world business decisions by forecasting future demand and helping organizations optimize inventory, staffing, and financial planning.

---

## 👨‍💻 Author

**Praneeth Varma Uddaraju**

Future Interns – Machine Learning Internship

Task Code: **ML**

Task: **Sales Forecasting System**
=======
# FUTURE_ML_01
>>>>>>> 77c99eea1b4653c189e16d0975dc8118f9cd005e
