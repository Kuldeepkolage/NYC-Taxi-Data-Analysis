# 🚕 NYC Taxi Data Analysis & Fare Prediction

## 📌 Project Overview

This project focuses on analyzing the NYC Yellow Taxi dataset and building machine learning models to predict taxi fare. It demonstrates a complete data science pipeline including data preprocessing, exploratory data analysis (EDA), statistical testing, machine learning, and big data processing using Apache Spark.

---

## 🎯 Objectives

* Perform data cleaning and preprocessing
* Handle missing values and outliers
* Analyze relationships between features using visualization
* Build machine learning models for prediction and classification
* Apply clustering to identify patterns in trips
* Perform large-scale data analysis using Apache Spark

---

## 📊 Dataset

* **Name:** NYC Yellow Taxi Trip Dataset

* **Type:** Real-world dataset

* **Features Include:**

  * Trip Distance
  * Fare Amount
  * Passenger Count
  * VendorID
  * Tip Amount
  * Total Amount
  * Pickup & Dropoff Time

* **Target Variable:** `fare_amount`

---

## 🧹 Data Preprocessing

* Removed missing values using `dropna()` and statistical methods
* Removed duplicate records
* Filtered invalid entries (distance ≤ 0, fare ≤ 0)
* Converted datetime columns
* Detected and removed outliers using **Z-score method**

---

## 📈 Exploratory Data Analysis (EDA)

Visualization techniques used:

* Histogram → Data distribution
* Boxplot → Outlier detection
* Scatter Plot → Relationship between variables
* Correlation Heatmap → Feature relationships

### 🔍 Key Insights:

* Strong positive correlation between **trip_distance** and **fare_amount**
* Majority of trips are short distance
* Outliers significantly affect model performance

---

## ⚖️ Data Scaling & Balancing

* Applied **Normalization & Standardization**
* Handled class imbalance using **SMOTE**

---

## 🤖 Machine Learning Models

### 1. Linear Regression

* Used for predicting fare amount
* Works well for continuous values

### 2. Random Forest Classifier

* Used for VendorID prediction
* Reduces overfitting and improves accuracy

### 3. K-Means Clustering

* Used to group trips into clusters
* Helps identify trip patterns

---

## 📊 Model Evaluation

### Regression Metrics:

* Mean Squared Error (MSE)
* R² Score

### Classification Metrics:

* Accuracy
* Confusion Matrix
* Precision & Recall

---

## ⚡ Big Data Processing (Apache Spark)

* Performed distributed data analysis using PySpark
* Batch processing: Vendor revenue analysis
* Streaming simulation: Real-time passenger count

---

## 📂 Project Structure

```
NYC-Taxi-Data-Analysis/
│
├── data/
├── notebooks/
├── report/
├── requirements.txt
├── README.md
```

---

## 🚀 Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* PySpark

---

## 📌 Conclusion

This project demonstrates how machine learning and big data tools can be used to analyze real-world datasets and generate meaningful insights. The models successfully predicted taxi fares and identified patterns in trip data.

---

## 🔮 Future Improvements

* Deploy as web application
* Use deep learning models
* Real-time prediction system

---
