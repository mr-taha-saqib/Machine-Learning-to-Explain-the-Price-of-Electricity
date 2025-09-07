# ⚡ Machine Learning to Explain the Price of Electricity

## 📌 Context
Every day, a multitude of factors impact the price of electricity:  
- **Local weather variations** (temperature, rain, wind) affect both generation and demand.  
- **Long-term phenomena** (e.g., global warming) influence supply and usage trends.  
- **Geopolitical events** (e.g., the war in Ukraine) affect commodity prices, which are key inputs in electricity generation.  
- **Energy mix differences** (nuclear, solar, hydro, gas, coal, etc.) vary by country.  
- **Import/export dynamics**: Countries trade electricity through dynamic European markets.  

These factors make electricity price modeling a complex task.  

---

## 🎯 Project Goal
The goal is to model electricity prices for **France** and **Germany** using weather, energy, and commercial data.  

- The challenge focuses on **explaining** electricity price variations (not just prediction).  
- The model outputs daily price variation of **electricity futures contracts** (24h maturity).  
- Futures contracts represent expected values under actual market conditions.  

---

## 🔄 Project Steps (CRISP-DM Methodology)
We adopt the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) methodology, which consists of:  
1. Business Understanding  
2. Data Understanding  
3. Data Preparation  
4. Modeling  
5. Evaluation  
6. Deployment  

This is an **iterative** process: each cycle brings new insights to refine previous steps.  

---

## 📂 Data Description
Three CSV datasets are provided:  
- **Data X (train/test)**: Input features  
- **Data Y (train/test)**: Output target values  
- **DataNew X**: New unlabeled data  

### Input Data Columns (35 total):
- **Identifiers**  
  - `ID`: Unique row identifier (linked to `DAY ID` & `COUNTRY`)  
  - `DAY ID`: Day identifier (dates anonymized)  
  - `COUNTRY`: Country identifier (`DE` = Germany, `FR` = France)  

- **Commodity price variations**  
  - `GAS RET` (European gas)  
  - `COAL RET` (European coal)  
  - `CARBON RET` (Carbon emissions futures)  

- **Weather measurements**  
  - `x TEMP` (temperature)  
  - `x RAIN` (rainfall)  
  - `x WIND` (wind speed)  

- **Energy production**  
  - `x GAS`, `x COAL`, `x HYDRO`, `x NUCLEAR`, `x SOLAR`, `x WINDPOW`, `x LIGNITE`  

- **Electricity use**  
  - `x CONSUMPTION` (total consumption)  
  - `x RESIDUAL LOAD` (after renewables)  
  - `x NET IMPORT`, `x NET EXPORT`  
  - `DE FR EXCHANGE`, `FR DE EXCHANGE` (cross-border flows)  

### Output Data
- `ID`: Matches input data  
- `TARGET`: Daily variation of 24h electricity baseload futures price  

### Dataset Size
- Training: **1494 rows**  
- Testing: **654 rows**  

---

## 🧹 Data Preparation
Tasks include:  
- Handling **missing values**  
- Ensuring **attribute comparability**  
- Merging/cleaning records  
- Creating **new attributes** if necessary  
- Splitting into **train/test subsets**  

👉 Reference: *Data Preparation with pandas*  

---

## 📊 Exploratory Data Analysis (EDA)
Steps:  
1. Identify the **target variable** (`TARGET`)  
2. Perform **EDA with charts/statistics**:  
   - Variable types, distributions, ranges  
   - Histograms, box plots, scatter plots  
   - Correlation matrix  
3. Interpret results to identify important factors affecting price variation  

👉 Reference: *Python for Data Science: EDA & K-Means*  

---

## 🤖 Data Modeling
Implement and compare multiple regression models:  

1. **Linear Regression**  
2. **Regularized Linear Regression**  
   - Ridge Regression  
   - Lasso Regression  
3. **K-Nearest Neighbors Regressor (KNN)**  
4. **Decision Tree Regression**  
5. **Bonus: Random Forest Regression**  

📌 Report must include explanations of methods not covered in class.  

---

## 📈 Evaluation
Models evaluated with:  
- **Spearman’s correlation** (main metric)  
- **R² (coefficient of determination)**  
- **RMSE (Root Mean Squared Error)**  

Tasks:  
1. **Hyperparameter optimization** for best performance  
2. **Model comparison & ranking**  
3. **Feature importance analysis** for best model  

👉 Reference: *How to Calculate Feature Importance with Python*  

---

## 💻 Programming Tools
- **Language**: Python  
- **Libraries**:  
  - Data Manipulation: `pandas`  
  - Visualization: `matplotlib`, `seaborn`  
  - Modeling: `scikit-learn`  

---
