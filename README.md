# Microsoft Stock Market Forecasting and Classification

## Project Overview
This project focuses on analyzing Microsoft's historical stock market data from 1986 to 2025 using Data Analysis and Machine Learning techniques.

The project includes:
- Exploratory Data Analysis (EDA)
- Time-Series Forecasting
- Regression Modeling
- Classification Modeling
- Model Evaluation

The main objective of this project is to understand stock market behavior, identify trends and volatility, and build predictive machine learning models for forecasting stock prices and predicting market movement.

---

## Dataset Information

The dataset contains Microsoft's historical stock market data including:

- Open Price
- High Price
- Low Price
- Close Price
- Adjusted Close Price
- Trading Volume

Dataset Type:
- Time-Series Financial Dataset

---

## Tools & Technologies Used

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Environment
- Jupyter Notebook

---

## Data Cleaning & Preprocessing

The following preprocessing steps were performed:

- Converted Date column into datetime format
- Checked missing values
- Removed duplicate records
- Set Date as index for time-series analysis

---

## Exploratory Data Analysis (EDA)

The project includes:

- Historical Closing Price Trend Analysis
- Trading Volume Analysis
- Annual Stock Performance
- Rolling Volatility Analysis
- Highest and Lowest Price Analysis

---

## Feature Engineering

New features were created to improve machine learning performance:

- Daily Returns
- Moving Average (MA10, MA50)
- Volatility
- Price Range
- Lag Features

These features helped the models understand historical trends and stock behavior.

---

## Machine Learning Models

### Regression Model
Model Used:
- Linear Regression

Goal:
- Predict next day stock closing price

Evaluation Metrics:
- MAE
- RMSE
- R² Score

### Classification Models
Models Used:
- Logistic Regression
- Random Forest Classifier

Goal:
- Predict whether stock price will move UP or DOWN

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1 Score

---

## Results

### Regression Model Performance
- MAE: 2.91
- RMSE: 4.27
- R² Score: 0.9985

### Classification Model Performance

#### Logistic Regression
- Accuracy: 46%

#### Random Forest
- Accuracy: 51.9%
- Better Recall and F1 Score

Random Forest performed better in capturing complex stock market behavior.

---

## Key Insights

- Microsoft stock showed strong long-term growth
- Market volatility increased during major financial events
- Feature engineering improved model performance
- Regression performed better than classification
- Stock market prediction remains challenging because of volatility

---

## Project Structure

```text
microsoft-stock-market-analysis/
│
├── Microsoft_Stock_Market_Analysis.ipynb
├── Microsoft_Stock_Project_Presentation.pdf
├── MSFT_Stock_Data.csv
├── README.md
└── images/
```



## Author

Meenakshi Sharma

