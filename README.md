# ANN-Portfolio-Performance-Predictor

# Investment Portfolio Performance Predictor

This project utilizes an Artificial Neural Network (ANN) to predict the annual return of investment portfolios based on historical financial metrics. By analyzing complex, non-linear patterns in financial data, this model assists in performance forecasting.

## 🚀 Objective
To build a high-performance regression model that predicts `annual_return` based on features such as age, income, risk score, and previous market performance.

## 📊 Dataset
The model was trained on the `PredictingInvestmentPortfolioPerformance.csv` dataset, containing 5,000 entries with 11 financial indicators.

## 🛠️ Technical Stack
* **Python**
* **TensorFlow/Keras** (for ANN architecture)
* **Scikit-Learn** (for preprocessing and evaluation)
* **Pandas & NumPy** (for data manipulation)

## 🧠 Model Architecture
The ANN was built using a Sequential model with:
* **Input Layer**: Normalized features.
* **Hidden Layers**: Dense layers with ReLU activation to learn non-linear patterns.
* **Dropout Layers**: Implemented (0.2 rate) to prevent overfitting.
* **Output Layer**: Linear activation for regression.

## 📈 Evaluation Results
* **MAPE**: [0.1445]
* **R2 Score**: [0.7743]

## 📝 How to Use
1. Clone this repository.
2. Install dependencies: `pip install pandas numpy scikit-learn tensorflow matplotlib`
3. Run the script: `python your_script_name.py`
