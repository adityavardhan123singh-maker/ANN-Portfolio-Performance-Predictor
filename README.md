# Investment Portfolio Performance Predictor

This project uses an Artificial Neural Network (ANN) to predict the annual return of investment portfolios based on investor demographics, risk tolerance, and historical performance metrics.

## 🚀 Objective
Build a regression ANN model to predict `annual_return` from features such as age, income, investment amount, risk score, experience, market exposure, diversification, and previous return.

## 📊 Dataset
The notebook loads `PredictingInvestmentPortfolioPerformance.csv` (5,000 rows, 11 columns) directly from the [YBIFoundation/DeepLearning](https://github.com/YBIFoundation/DeepLearning/raw/main/PredictingInvestmentPortfolioPerformance.csv) repository.

The two target-derived columns (`return_binary` and `return_category`) are excluded from the input features `X` to prevent target leakage, leaving 8 input features.

## 🛠️ Technical Stack
* **Python**
* **TensorFlow / Keras** (ANN regression model)
* **Scikit-Learn** (train/test split, `StandardScaler`, evaluation metrics)
* **Pandas & NumPy** (data handling)
* **Matplotlib** (data visualization)

## 🧠 Model Architecture
Sequential ANN model trained with `Adam(learning_rate=0.001)`, `mse` loss, `mae` metric, `batch_size=32`, `epochs=100`, and `validation_split=0.2`:
* **Input Layer**: `Input(shape=(8,))` (standardized features via `StandardScaler`)
* **Hidden Layer 1**: `Dense(64, activation='relu')` + `Dropout(0.2)`
* **Hidden Layer 2**: `Dense(32, activation='relu')` + `Dropout(0.2)`
* **Hidden Layer 3**: `Dense(16, activation='relu')`
* **Output Layer**: `Dense(1, activation='linear')`

## 📈 Evaluation Results
On the 80/20 test split (`random_state=2529`, `tf.keras.utils.set_random_seed(2529)`):
* **R2 Score**: `0.7516`
* **RMSE**: `3.1441`
* **MAPE**: `0.1487`

> **Note:** `annual_return` includes negative values and one `0.0` value (row 706), so MAPE can become unstable across different random splits. Use **R2 Score** and **RMSE** as the primary metrics.

## 📝 How to Use
### Option 1: Google Colab (Recommended)
1. Upload `ANN_Portfolio_Performance_Predictor.ipynb` to [Google Colab](https://colab.research.google.com/) (or open it directly from GitHub in Colab).
2. Click **Runtime → Run all**.

### Option 2: Local Jupyter Notebook
1. Clone this repository:
   ```bash
   git clone https://github.com/adityavardhan123singh-maker/ANN-Portfolio-Performance-Predictor.git
   cd ANN-Portfolio-Performance-Predictor
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook ANN_Portfolio_Performance_Predictor.ipynb
   ```
