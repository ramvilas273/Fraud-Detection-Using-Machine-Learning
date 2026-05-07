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
5. Model Training  
6. Model Evaluation  
7. Model Saving  
8. Deployment using Streamlit  

---

## 🤖 Model Used

- Machine Learning Classification Model  
- Pipeline saved using Joblib  

---

## 📈 Features

- Real-time fraud prediction  
- User-friendly Streamlit interface  
- Detects suspicious transactions instantly  
- End-to-end ML pipeline  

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

## 🧠 Key Insights

- Transaction amount strongly impacts fraud probability  
- Balance inconsistencies can indicate fraud  
- Transaction type is an important feature  
- ML models help automate fraud detection efficiently  

---

## 📌 Future Improvements

- Improve model accuracy  
- Add deep learning models  
- Deploy on cloud  
- Add real-time transaction monitoring dashboard  

---

## 👨‍💻 Author

**Ram Vilas**  
Data Science & AI Enthusiast  

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
