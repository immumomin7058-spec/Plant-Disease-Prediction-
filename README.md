📌 Project Overview

Plant diseases can significantly reduce crop yield and quality. Early detection using Machine Learning can help farmers take timely action and reduce agricultural losses.

This project builds a Plant Disease Prediction system using a CSV-based dataset and classification algorithms in Python.

The model is trained to predict the disease class based on input features provided in the dataset.

📂 Project Files
Plant-Disease-Prediction/
│
├── plant_disease_dataset.csv
├── Plant Disease Prediction.ipynb
└── README.md

📄 Dataset File

plant_disease_dataset.csv

Contains structured data with feature columns and a target disease column.

📓 Notebook File

Plant Disease Prediction.ipynb

Contains:

Data preprocessing

Exploratory Data Analysis (EDA)

Model training

Model evaluation

Prediction results

🎯 Objective

Clean and preprocess plant disease dataset

Perform Exploratory Data Analysis

Train a Machine Learning classification model

Evaluate model performance

Predict plant diseases accurately

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook / Kaggle Notebook

⚙️ Workflow
1️⃣ Data Loading

The dataset is loaded using:

import pandas as pd
df = pd.read_csv("plant_disease_dataset.csv")

2️⃣ Data Preprocessing

Checked missing values

Encoded categorical variables

Split dataset into training and testing sets

Applied feature scaling (if required)

3️⃣ Exploratory Data Analysis

Checked dataset shape

Visualized disease distribution

Analyzed feature relationships

4️⃣ Model Building

Applied Logistic Regression (or selected ML model)

Trained using training dataset

5️⃣ Model Evaluation

Accuracy Score

Confusion Matrix

Classification Report

📊 Model Performance

The model performance is evaluated using:

Accuracy

Precision

Recall

F1 Score

Final accuracy depends on preprocessing and model selection.

▶️ How to Run This Project

Open Jupyter Notebook or Kaggle

Upload:

plant_disease_dataset.csv

Plant Disease Prediction.ipynb

Run all cells

View model accuracy and predictions

🚀 Future Improvements

Use Random Forest or XGBoost for better accuracy

Apply Deep Learning techniques

Build web app using Streamlit

Deploy model for real-time predictions