<p align="center">
  <img src="https://media.giphy.com/media/QTfX9Ejfra3ZmNxh6B/giphy.gif" width="200">
</p>

<h1 align="center">🏥 Medical Insurance Charges Prediction 💡</h1>

<p align="center">
  <b>Analyzing and predicting insurance charges using Machine Learning models</b><br>
  <img src="https://img.shields.io/badge/Python-3.9+-blue?logo=python">
  <img src="https://img.shields.io/badge/Scikit--Learn-Modeling-yellow?logo=scikitlearn">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen">
</p>

---

## 📊 Dataset Overview

| Feature | Description |
|----------|--------------|
| **Rows** | 1338 |
| **Columns** | 7 |
| **Target** | `charges` |
| **Missing Values** | ❌ None |
| **Duplicate Values** | ❌ None |

🧠 The dataset contains demographic and health-related data used to predict **medical insurance charges**.

---

## 🧹 Data Preprocessing Summary

✨ **Steps Performed:**
- Separated **categorical (text)** and **numerical (number)** columns  
- Divided numerical columns into **integers** and **floats**  
- Detected column types and converted them where needed  
- Applied **log transformation** on `charges` to fix skewness  
- Used **LabelEncoder** to convert categorical columns into numeric form  
- Built a **correlation matrix** and **heatmap** to visualize feature relationships  



---

## 🌈 Model Performance Comparison

| 🧠 Model | 🎯 Accuracy (R² ×100) | 📉 MAE | 📊 RMSE | 💬 Remarks |
|-----------|------------------------|---------|-----------|------------|
| Linear Regression | 71.09% | 0.3142 | 0.5078 | Decent |
| Random Forest | 77.15% | 0.2123 | 0.4515 | Better performance |
| Decision Tree | 71.09% | 0.3142 | 0.5078 | Similar to Linear Regression |
| 🌟 **Gradient Boosting** | **78.91% ✅** | **0.2082** | **0.4338** | 🏆 **Best Overall Model** |
| Support Vector Regressor (SVR) | 47.14% ❌ | 0.4587 | 0.6867 | Weak performance |

---

## 🧩 Technologies & Libraries Used
- 🐍 **Python 3.9+**  
- 📦 **Pandas**, **NumPy** — Data handling  
- 📊 **Matplotlib**, **Seaborn** — Data visualization  
- ⚙️ **Scikit-learn** — ML models and evaluation  

---

## 🏁 Conclusion
🎯 The **Gradient Boosting Regressor** outperformed all models with the **highest accuracy (78.91%)**  
and **lowest error rates**, making it the **best model for predicting medical insurance charges**.



---

### 💫 Author
**👩‍💻 Developed by:** *Momna Zakir*  
✨ *“Turning data into insights, one model at a time.”*

