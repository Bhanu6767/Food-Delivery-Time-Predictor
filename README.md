🍔 Food Delivery Time and Late-Order Predictor

📌 Project Overview

A student Machine Learning project that predicts food delivery time and identifies orders at risk of being delivered late.

The project analyses historical food delivery data to understand how factors such as distance, traffic, weather, preparation time and delivery commitments influence delivery performance.

🎯 Project Objectives

* Predict estimated food delivery time.
* Identify orders that may be delivered late.
* Analyse factors affecting delivery performance.
* Explore how machine learning can support delivery planning.

🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

📊 Dataset

* Original dataset: 3,440 records and 17 columns.
* Cleaned dataset: 3,385 records after removing duplicates and invalid records.
* Includes delivery distance, traffic, weather, preparation time, ratings and delivery information.

🤖 Machine Learning Models

Regression

* Linear Regression
* Decision Tree Regression

Classification

* Logistic Regression
* Decision Tree Classification

📈 Model Results

Delivery Time Prediction

* Best model: Decision Tree Regression
* R² Score: 0.798
* MAE: 5.54 minutes
* RMSE: 7.82 minutes

Late-Order Classification

* Best model: Logistic Regression
* Accuracy: 0.889
* Precision: 0.848
* Recall: 0.773
* F1 Score: 0.809

🔍 Key Findings

* Traffic conditions and delivery distance are important factors affecting delivery time.
* Traffic score, distance and promised delivery time were the top three features in the regression tree.
* The project also explores estimated delivery-time ranges and late-order risk.

✨ Project Features

* Data cleaning and preprocessing.
* Exploratory Data Analysis (EDA).
* Delivery-time prediction.
* Late-order risk classification.
* Model comparison and evaluation.
* Estimated delivery-time ranges.

📁 Project Files

* delivery_predictor_project.ipynb – Complete Jupyter/Google Colab notebook.
* food_orders_project.csv – Dataset used for the project.
* README.md – Project documentation.

▶️ How to Run

1. Open the notebook in Google Colab.
2. Upload food_orders_project.csv when prompted.
3. Run the notebook cells from top to bottom.
4. Review the data analysis, model training and evaluation results.

🎓 Project Information

Created as a student Machine Learning project to practise Python, data analysis and machine learning techniques on a food delivery use case.

This project is intended for learning and demonstration purposes. Model performance may vary on new datasets.

Author: Bhanu Partap Singh