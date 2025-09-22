# DataAnalytics-Cardiovascular-Diseases-Risk-Prediction-by-Clinical-Estimators
A data analytics project predicting cardiovascular disease risk using clinical indicators such as cholesterol, blood pressure, and exercise-induced angina. Applied statistical tests (t-test, logistic regression, chi-square) and built predictive models in Python to identify key risk factors
## 📊 Project Overview
This project applies statistical and machine learning techniques to predict cardiovascular disease (CVD) risk using clinical indicators. The dataset includes patient attributes such as age, blood pressure, cholesterol levels, chest pain type, and exercise-induced angina. The goal is to evaluate the relationship between key clinical estimators and heart disease presence, and to identify significant predictors of CVD.

## 🛠️ Methodology
- **Exploratory Data Analysis (EDA):** Statistical summaries, distributions, and correlations of clinical variables.  
- **Hypothesis Testing:**  
  - T-test on cholesterol levels between heart disease and non-heart disease patients.  
  - Logistic regression on resting blood pressure × chest pain type interaction.  
  - Chi-square test for exercise-induced angina vs. heart disease.  
- **Modeling:** Built predictive models (Logistic Regression, baseline ML estimators) to evaluate disease likelihood.  
- **Validation Metrics:** Accuracy, pseudo R², Chi-square statistics, and p-values for significance testing.  

## 📈 Key Results
- Cholesterol mean difference was not statistically significant (p ≈ 0.129).  
- Logistic regression with interaction terms improved model fit (pseudo-R² ≈ 0.209).  
- Strong association found between exercise-induced angina and heart disease (χ² ≈ 57.3, p < 0.001).  
- Demonstrated how simple clinical indicators can help stratify cardiovascular risk.  

## 🔧 Tools & Technologies
- Python (pandas, NumPy, scikit-learn, statsmodels)  
- Jupyter Notebook  
- Data visualization with Matplotlib & Seaborn  
- Statistical analysis in Excel  

## 🚀 Key Learning
This project illustrates the importance of combining hypothesis-driven analysis with predictive modeling. It shows how basic clinical data, when analyzed rigorously, can support early detection and risk assessment of cardiovascular diseases.
