# OIBSIP_DataAnalytics_Task4
# House Price Prediction using Linear Regression

## 📌 Objective
The objective of this project is to build a predictive model using Linear Regression
to estimate house prices based on various numerical features. This project focuses
on understanding the relationship between housing attributes and property prices
and evaluating the performance of the regression model.

---

## 📂 Dataset Description
The project uses the Boston Housing dataset, which contains information about
housing in Boston suburbs. Each record represents a house with multiple numerical
features influencing its price.

Target Variable:
- MEDV – Median value of owner-occupied homes

Features include:
- Crime rate
- Average number of rooms
- Accessibility to highways
- Property tax rate
- Pupil–teacher ratio
- And other socio-economic factors

---

## 🛠 Tools & Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔧 Methodology

### 1️⃣ Data Loading & Inspection
- Loaded the dataset from CSV format
- Checked data types, structure, and missing values

### 2️⃣ Data Preprocessing
- Handled missing values using median imputation
- Ensured all features were in numerical format

### 3️⃣ Exploratory Analysis
- Analyzed correlations between features
- Used a correlation heatmap to identify influential variables

### 4️⃣ Model Development
- Selected MEDV as the target variable
- Split the data into training and testing sets
- Trained a Linear Regression model using Scikit-learn

### 5️⃣ Model Evaluation
- Evaluated model performance using:
  - Mean Squared Error (MSE)
  - R-squared (R²) score
- Visualized actual vs predicted house prices

---

## 📊 Results & Insights
- The Linear Regression model achieved a reasonable R² score,
  indicating a good fit between features and target values.
- The Actual vs Predicted plot shows that predicted prices closely
  follow actual prices for most observations.
- Certain features have a stronger influence on house prices than others.

---

## ✅ Conclusion
This project demonstrates the practical application of Linear Regression for
predicting house prices. It highlights the importance of feature analysis,
model evaluation, and visualization in building reliable predictive models.
The project serves as a strong foundation for further improvements using
advanced regression techniques.

---

## 📁 Project Files
- House_Price_Prediction_Boston.ipynb
- boston.csv
- README.md
