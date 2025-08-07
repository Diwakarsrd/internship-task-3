# 📊 Linear Regression with Scikit-learn

This project demonstrates a simple Linear Regression workflow using **Scikit-learn** on synthetic data. It covers data generation, preprocessing, model training, evaluation, and visualization.

## ✅ Project Tasks

1. Import and preprocess the dataset  
2. Split data into train-test sets  
3. Fit a Linear Regression model using `sklearn.linear_model`  
4. Evaluate the model using MAE, MSE, and R²  
5. Plot regression line and interpret coefficients  

## 🛠️ Tech Stack

- Python  
- NumPy  
- Matplotlib  
- Scikit-learn  

## 📁 Dataset

The dataset is generated using `sklearn.datasets.make_regression` to simulate a simple linear relationship with noise.

```python
from sklearn.datasets import make_regression
X, y = make_regression(n_samples=100, n_features=1, noise=10, random_state=42)
