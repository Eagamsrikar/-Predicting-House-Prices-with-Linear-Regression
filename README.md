# Predicting House Prices with Linear Regression

## 📌 Project Overview

This project focuses on building a **predictive model to estimate house prices using Linear Regression**, a fundamental machine learning algorithm. The goal is to analyze housing data, identify important features that influence house prices, and develop a model capable of predicting the price of houses based on these features.

House price prediction is widely used in the **real estate industry**, helping buyers, sellers, and investors make informed decisions.

---

## 🎯 Objectives

* Explore and understand the housing dataset.
* Clean and preprocess the data to ensure quality.
* Select relevant features affecting house prices.
* Train a **Linear Regression model** to predict house prices.
* Evaluate model performance using statistical metrics.
* Visualize relationships between predicted and actual values.

---

## 📂 Dataset Description

The dataset contains various attributes related to housing properties, including:

* **longitude** – Geographic coordinate
* **latitude** – Geographic coordinate
* **housing_median_age** – Median age of houses in the area
* **total_rooms** – Total number of rooms
* **total_bedrooms** – Total number of bedrooms
* **population** – Population of the area
* **households** – Number of households
* **median_income** – Median income of residents
* **ocean_proximity** – Location relative to the ocean
* **median_house_value** – Target variable (house price)

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical computations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Scikit-learn** – Machine learning implementation

---

## ⚙️ Project Workflow

### 1️⃣ Data Collection

* Loaded the housing dataset using Pandas.
* Examined dataset structure and attributes.

### 2️⃣ Data Exploration & Cleaning

* Checked for missing values.
* Filled missing values using median imputation.
* Ensured data consistency and quality.

### 3️⃣ Feature Selection

* Identified important features influencing house prices.
* Converted categorical features into numerical format using **One-Hot Encoding**.

### 4️⃣ Model Training

* Split the dataset into **training and testing sets**.
* Applied **Linear Regression** using Scikit-learn.
* Trained the model to learn relationships between features and house prices.

### 5️⃣ Model Evaluation

Evaluated model performance using:

* **Mean Squared Error (MSE)** – Measures prediction error
* **R² Score** – Indicates how well the model explains variance in the data

### 6️⃣ Visualization

* Generated correlation heatmaps.
* Created scatter plots comparing **actual vs predicted house prices**.

---

## 📊 Key Outcomes

* Built a predictive model capable of estimating house prices.
* Identified key factors affecting housing prices such as income and location.
* Demonstrated the use of machine learning for real-world prediction tasks.

---

## 🚀 How to Run the Project

### Step 1: Install Required Libraries

```id="jcvdri"
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Step 2: Add Dataset

Place the dataset file:

```id="ozqn2g"
housing.csv
```

in the project folder.

### Step 3: Run the Script

```id="utbspu"
python house_price_prediction.py
```

---

## 📈 Output

The project generates:

* Trained Linear Regression model
* Prediction results for house prices
* Model evaluation metrics (MSE and R²)
* Visualizations showing model performance

---

## ✅ Skills Demonstrated

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Linear regression modeling
* Model evaluation
* Data visualization

---

## 🔮 Future Enhancements

* Implement advanced regression models (Random Forest, Gradient Boosting).
* Improve prediction accuracy using feature scaling.
* Build an interactive dashboard for house price prediction.
* Deploy the model as a web application.

---
