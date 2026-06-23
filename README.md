# 📉 Customer Churn Analysis & PCA

An end-to-end data analysis project focused on customer churn prediction data, including data cleaning, preprocessing, exploratory data analysis (EDA), feature encoding, dimensionality reduction using PCA, and visualization.

---

## 📌 Project Overview

Customer churn is one of the most important business metrics. This project analyzes customer behavior data to identify patterns related to churn and prepares the dataset for machine learning and predictive modeling.

The workflow includes:

- Data Cleaning
- Missing Value Treatment
- Outlier Detection & Handling
- Categorical Encoding
- Exploratory Data Analysis
- Principal Component Analysis (PCA)
- Data Visualization

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## 📂 Project Structure

```text
├── data_analysis.ipynb
├── cleaned_churn_data.csv
├── pca_churn_data.csv
├── fig1_distributions.png
├── fig2_categories.png
├── fig3_correlation.png
├── fig4_pca.png
└── README.md
```

---

## 🔍 Analysis Workflow

### 1. Data Loading

The customer churn dataset is loaded and inspected for:

- Dataset shape
- Missing values
- Duplicate records
- Data types

---

### 2. Data Cleaning

#### Invalid Values Handling

The following invalid entries are replaced with missing values:

```python
ERROR
UNKNOWN
?
N/A
```

#### Duplicate Removal

Duplicate records are removed to improve data quality.

#### Missing Value Treatment

Numeric columns:

- tenure
- MonthlyCharges
- TotalCharges
- SeniorCitizen

are converted to numeric format and filled using median values.

Categorical columns are filled using the most frequent value (mode).

---

### 3. Outlier Detection

Outliers are identified using the Interquartile Range (IQR) method and capped within acceptable boundaries.

Applied on:

- tenure
- MonthlyCharges
- TotalCharges

---

### 4. Feature Encoding

Categorical variables are transformed into numerical values using:

```python
LabelEncoder()
```

Examples include:

- Gender
- Contract Type
- Internet Service
- Payment Method
- Churn

---

### 5. Feature Scaling

All features are standardized using:

```python
StandardScaler()
```

to ensure equal contribution during PCA.

---

### 6. Principal Component Analysis (PCA)

PCA is applied to:

- Reduce dimensionality
- Retain most of the dataset variance
- Improve visualization and feature understanding

The dataset is reduced to:

```python
n_components = 2
```

Resulting in:

- PC1
- PC2

---

## 📊 Visualizations

### 📈 Figure 1 – Numerical Features Distribution

Distribution analysis for:

- Tenure
- Monthly Charges
- Total Charges

---

### 📊 Figure 2 – Churn Analysis by Categories

Shows churn percentage across:

- Contract Types
- Internet Service Types

---

### 🔥 Figure 3 – Correlation Matrix

Heatmap displaying relationships between numerical and encoded variables.

---

### 🧠 Figure 4 – PCA Visualization

Contains:

- Explained Variance Analysis
- PCA Scatter Plot

Used to visualize customer segments in reduced dimensions.

---

## 📤 Outputs

### Cleaned Dataset

```text
cleaned_churn_data.csv
```

Contains cleaned and processed customer data.

### PCA Dataset

```text
pca_churn_data.csv
```

Contains:

```text
PC1
PC2
Churn
Contract
InternetService
```

---

## ▶️ Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 🚀 Run the Project

```bash
jupyter notebook data_analysis.ipynb
```

or

```bash
jupyter lab
```

---

## 📚 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Feature Encoding
- Outlier Handling
- Exploratory Data Analysis (EDA)
- PCA
- Statistical Analysis
- Data Visualization
- Business Data Analytics

---

## 🎯 Business Value

This project helps understand:

- Why customers leave a service
- Which customer groups are more likely to churn
- The relationship between contracts, services, and customer retention

---

## 👨‍💻 Author

Data Analysis project focused on customer churn analytics and dimensionality reduction using Python and Scikit-Learn.
