# 🌡️ WWII Weather Dataset – Conditions Prediction

## 📌 Project Overview  
This project uses the **WeatherWWII dataset** to predict **Mean Temperature**.  
The goal was to compare **Linear Regression** with **Ridge, Lasso, and ElasticNet** regularization methods.

---

## 🗂 Dataset
- Source: [Weather Conditions in World War Two (Kaggle)](https://www.kaggle.com/datasets/smid80/weatherww2)  
- Features:  
  - `Precip`, `MaxTemp`, `MinTemp`, `Snowfall`,  
    `YR`, `MO`, `DA`, `SNF`  
- Target:  
  - `MeanTemp` (daily mean temperature).  

---

## ⚙️ Workflow  
- Data Cleaning: handled missing values, removed duplicates, dropped irrelevant columns (e.g., STA, Date).  
- EDA: correlation analysis showed **MeanTemp ~ MinTemp & MaxTemp**.  
- Modeling: trained **Linear, RidgeCV, LassoCV, ElasticNetCV**.  
- Feature Selection: **LassoCV** identified only **MinTemp & MaxTemp** as necessary.  

---

## 📊 Results  
| Model                           | R²      | Adjusted R² |
|---------------------------------|---------|-------------|
| Linear Regression (all features)| 0.9949  | 0.9949      |
| RidgeCV                          | 0.9949  | 0.9949      |
| LassoCV                          | 0.9949  | 0.9949      |
| ElasticNetCV                     | 0.9948  | 0.9948      |
| Reduced Linear (MinTemp+MaxTemp) | 0.9949  | 0.9949      |

---

## 📌 Key Insight  
- The dataset is highly correlated: **MeanTemp can be explained almost entirely by MinTemp and MaxTemp**.  
- Regularization confirmed the redundancy of other features.  

---

✨ This project is part of my journey into Machine Learning and Regression modeling.
