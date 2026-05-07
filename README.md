# 💳 Fraud Detection System

A Machine Learning project that predicts whether a financial transaction is **Fraudulent** or **Legitimate** based on transaction details.

This project includes a **Streamlit web application** for real-time fraud prediction.

---

## 🚀 Project Overview

Fraudulent transactions cause major financial losses for banks and businesses.  
This project helps detect suspicious transactions using Machine Learning techniques.

The model analyzes transaction patterns and predicts whether a transaction is:
- ✅ Legitimate  
- ❌ Fraudulent  

---

## 📁 Dataset

Dataset used:  
https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset

### Features:
- Transaction Type  
- Amount  
- Old Balance (Sender)  
- New Balance (Sender)  
- Old Balance (Receiver)  
- New Balance (Receiver)  

### Target:
- Fraud Detection (0 = Legitimate, 1 = Fraud)

---

## ⚙️ Workflow

1. Data Cleaning  
2. Exploratory Data Analysis (EDA)  
3. Feature Engineering  
4. Data Preprocessing  
5. Pipeline Creation  
6. Model Training  
7. Model Evaluation  
8. Model Saving  
9. Deployment using Streamlit  

---

## 🤖 Model Used

### Machine Learning Pipeline
- StandardScaler for numerical features  
- OneHotEncoder for categorical features  
- Logistic Regression Classifier  

Pipeline Architecture:
- ColumnTransformer
- StandardScaler
- OneHotEncoder
- LogisticRegression

---

## 📈 Model Performance

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|------|-----------|--------|----------|---------|
| 0 (Legitimate) | 1.00 | 0.95 | 0.97 | 1,906,322 |
| 1 (Fraud) | 0.02 | 0.94 | 0.04 | 2,464 |

### Overall Metrics

- Accuracy: **94.71%**
- Macro Average F1-Score: **0.51**
- Weighted Average F1-Score: **0.97**

---

## 🔍 Confusion Matrix

| Actual / Predicted | Legitimate | Fraud |
|-------------------|------------|-------|
| Legitimate | 1,805,501 | 100,821 |
| Fraud | 160 | 2,304 |

---

## 🧠 Key Insights

- The dataset is highly imbalanced  
- Logistic Regression achieved high overall accuracy  
- Fraud transactions are detected with high recall (94%)  
- Precision for fraud class is low due to class imbalance  
- Preprocessing pipeline improves workflow automation  

---

## 💻 Streamlit App

The application allows users to:

- Enter transaction details  
- Predict whether the transaction is fraudulent  
- View prediction instantly  

---

## ▶️ How to Run

### 1. Clone Repository
```bash
git clone https://github.com/your-username/fraud-detection-system.git
cd fraud-detection-system
```

### 2. Install Requirements
```bash
pip install -r requirements.txt
```

### 3. Run App
```bash
streamlit run app.py
```

---

## 📦 Required Files

- `app.py`  
- `model.ipynb`  
- `fraud_detection_pipeline.pkl`  

---

## 🛠️ Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Joblib  
- Streamlit  

---

## 📌 Future Improvements

- Apply SMOTE / balancing techniques  
- Try advanced ensemble models  
- Deploy on cloud  
- Add real-time monitoring dashboard  

---

## 👨‍💻 Author

**Ram Vilas**  
Data Science & AI Enthusiast  

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
