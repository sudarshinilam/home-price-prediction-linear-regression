# 🏠 Home Price Prediction with Multiple Features

This project uses **Linear Regression** to predict home prices based on:
- Area (in square feet)
- Number of bedrooms
- Age of the house

The model handles missing data and trains a multivariate linear regression model using `scikit-learn`.

---

## 📊 Dataset Overview

The training dataset (`homeprice.csv`) contains:

| Area (sqft) | Bedrooms | Age (years) | Price (₹) |
|-------------|----------|-------------|-----------|
| 2600        | 3        | 20          | 550000    |
| 3000        | 4        | 15          | 565000    |
| 3200        | *Missing*| 18          | 610000    |
| 3600        | 3        | 30          | 595000    |
| 4000        | 5        | 8           | 760000    |

The missing bedroom value is filled using the **median**.

---
🧠 Machine Learning Model
We used LinearRegression() from sklearn.linear_model with:
python
Copy code
reg.fit(df[['area', 'bedrooms', 'age']], df.price)
This creates a model of the form:
price = (m1 * area) + (m2 * bedrooms) + (m3 * age) + b

📈 Example Predictions

Predicted price for [3000 sqft, 3 bedrooms, 40 yrs]: ₹579,000
Predicted price for [2500 sqft, 4 bedrooms, 5 yrs]: ₹617,000


