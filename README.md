# Regression Metrics

This document describes commonly used evaluation metrics for regression models.  
Regression metrics measure how close the predicted values are to the actual values.

---

## 1. Mean Absolute Error (MAE)

**Definition:**  
Average of the absolute differences between actual and predicted values.

**Formula:**  
MAE = (1 / n) × Σ |yᵢ − ŷᵢ|

**Characteristics:**
- Easy to interpret
- Same unit as the target variable
- Not sensitive to outliers compared to MSE

---

## 2. Mean Squared Error (MSE)

**Definition:**  
Average of the squared differences between actual and predicted values.

**Formula:**  
MSE = (1 / n) × Σ (yᵢ − ŷᵢ)²

**Characteristics:**
- Penalizes large errors heavily
- Differentiable (useful for optimization)
- Sensitive to outliers

---

## 3. Root Mean Squared Error (RMSE)

**Definition:**  
Square root of the Mean Squared Error.

**Formula:**  
RMSE = √MSE

**Characteristics:**
- Same unit as the target variable
- More interpretable than MSE
- Penalizes large errors

---

## 4. R² Score (Coefficient of Determination)

**Definition:**  
Measures how well the regression model explains the variance in the target variable.

**Formula:**  
R² = 1 − (Σ(yᵢ − ŷᵢ)² / Σ(yᵢ − ȳ)²)

**Range:**
- 1 → Perfect prediction
- 0 → Model performs same as mean prediction
- < 0 → Worse than mean prediction

---

## 5. Adjusted R²

**Definition:**  
Adjusted version of R² that accounts for the number of predictors.

**Formula:**  
Adjusted R² = 1 − [(1 − R²)(n − 1) / (n − p − 1)]

Where:
- n = number of samples  
- p = number of predictors

**Characteristics:**
- Useful for comparing models with different numbers of features

---

## 6. Mean Absolute Percentage Error (MAPE)

**Definition:**  
Average of absolute percentage errors.

**Formula:**  
MAPE = (100 / n) × Σ |(yᵢ − ŷᵢ) / yᵢ|

**Characteristics:**
- Expressed as a percentage
- Not suitable when actual values are zero or near zero

---

## 7. Explained Variance Score

**Definition:**  
Measures the proportion of variance explained by the model.

**Formula:**  
Explained Variance
