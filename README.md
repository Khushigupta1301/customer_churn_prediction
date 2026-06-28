# Customer Churn Prediction Using Machine Learning

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses such as telecom, banking, insurance, and streaming services. This project aims to predict whether a customer is likely to leave a service based on historical customer data using machine learning classification techniques.

The model analyzes customer demographics, account information, and service usage to identify customers who are at risk of churning. Businesses can use these predictions to improve customer retention through targeted marketing strategies and personalized offers.

---

## 🎯 Problem Statement

Customer acquisition is significantly more expensive than customer retention. Therefore, it is important for companies to identify customers who are likely to leave before they actually churn.

The objective of this project is to build a machine learning model that accurately predicts customer churn and identifies the key factors influencing customer retention.

---

## 📊 Dataset

**Dataset Name:** Telco Customer Churn Dataset

The dataset contains information about telecom customers including:

- Customer demographics
- Account information
- Services subscribed
- Monthly charges
- Total charges
- Contract type
- Payment method
- Customer tenure
- Churn status (Target Variable)

### Target Variable

- **Churn = Yes** → Customer leaves the service
- **Churn = No** → Customer continues using the service

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

---

## 📁 Project Structure

```
Customer-Churn-Prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── Customer_Churn_Prediction.ipynb
│
├── models/
│   └── churn_model.pkl
│
├── README.md
└── requirements.txt
```

---

## ⚙️ Project Workflow

### 1. Data Collection
- Imported the Telco Customer Churn dataset.

### 2. Data Preprocessing
- Removed unnecessary columns.
- Handled missing values.
- Converted categorical variables into numerical values.
- Cleaned and formatted the dataset.

### 3. Exploratory Data Analysis (EDA)
Performed visualization to understand customer behavior:
- Churn distribution
- Monthly charges analysis
- Customer tenure analysis
- Correlation heatmap
- Feature relationships

### 4. Feature Engineering
Selected relevant customer attributes for model training.

### 5. Model Training
Implemented machine learning classification models including:
- Logistic Regression
- Random Forest Classifier

### 6. Model Evaluation
Evaluated model performance using:
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1 Score
- Classification Report

### 7. Model Saving
Saved the trained model using Joblib for future predictions.

---

## 📈 Results

The machine learning model successfully predicts customer churn based on customer information.

Key observations include:

- Customers with shorter tenure are more likely to churn.
- Higher monthly charges increase churn probability.
- Long-term contracts reduce churn.
- Contract type is one of the most influential features.

The Random Forest model achieved an accuracy of approximately **80%** on the test dataset.

---

## 📊 Sample Visualizations

The project includes:

- Customer Churn Distribution
- Correlation Heatmap
- Monthly Charges vs Churn
- Tenure vs Churn
- Feature Importance Graph
- Confusion Matrix

---

## 🚀 Future Improvements

- Hyperparameter tuning using GridSearchCV.
- Implement XGBoost and LightGBM models.
- Handle class imbalance using SMOTE.
- Deploy the model using Streamlit or Flask.
- Integrate real-time customer prediction.

---

## 💼 Skills Demonstrated

- Data Cleaning
- Data Visualization
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning
- Classification Algorithms
- Model Evaluation
- Predictive Analytics

---

## ▶️ How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/your-username/Customer-Churn-Prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Customer_Churn_Prediction.ipynb
```

Run all cells sequentially.

---

## 📌 Applications

Customer churn prediction can be applied in:

- Telecommunications
- Banking
- Insurance
- E-commerce
- SaaS Platforms
- Subscription-based Businesses
- OTT Streaming Services

---

## 👩‍💻 Author

**Khushi Gupta**

Bachelor of Technology (Computer Science)

Interested in Machine Learning, Data Science, Web Development, and Artificial Intelligence.

---

## ⭐ If you found this project useful, consider giving it a star on GitHub!
