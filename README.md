## 🛡️ Insurance Category Predictor

A machine learning–powered application that predicts an insurance premium category based on user demographics, lifestyle factors, and financial attributes. The project combines a FastAPI backend for inference and a Streamlit frontend for user interaction, making it suitable for real-world ML deployment scenarios.

---

## ✨ Features

- 🧠 **Machine Learning–Based Insurance Category Prediction**
- ⚖️ **Automatic Feature Engineering (BMI, Risk Level, Age Group)**
- 🧪 **Validated User Input using Pydantic**
- 🚀 **FastAPI Backend for Model Inference**
- 🎨 **Streamlit Frontend for Interactive Predictions**
- 📊 **Production-Ready Model Loading (`.pkl`)**

---

## 📁 Dataset & Model Information

| File              |               Description                   |
|-------------------|---------------------------------------------|
| `insurance.csv`   | Historical insurance data used for training |
| `model.pkl`       | Trained ML model used for prediction        |

- 🎯 Target: **Insurance Premium Category**
- 🧮 Engineered features:
  - BMI
  - Lifestyle risk
  - Age group
  - City tier

---

## 🎯 Project Objectives

- Predict insurance premium category based on user profile
- Demonstrate end-to-end ML deployment workflow
- Build a clean API layer for model inference
- Provide a user-friendly frontend for non-technical users
- Follow best practices for ML + backend integration

---

## 🔍 Key Steps Performed

- 📥 Data preprocessing and feature engineering
- 🧠 Model training and serialization using `pickle`
- 🧾 Input validation with Pydantic models
- ⚙️ FastAPI endpoint for prediction (`/predict`)
- 🎨 Streamlit UI to collect user inputs
- 🔗 Frontend–backend integration using HTTP requests

---

## 📊 Insights Gained

- 🧠 Feature engineering significantly improves model interpretability
- ⚖️ Derived metrics like BMI and lifestyle risk add predictive power
- 🚀 FastAPI enables fast and scalable ML inference
- 🎯 Clear API contracts prevent frontend-backend mismatch
- ✅ Separation of concerns improves maintainability

---

## 🔧 Tech Stack

| Tech         |     Purpose        |
|--------------|--------------------|
| Python       | Core programming   |
| Pandas       | Data manipulation  |
| Scikit-learn | Machine learning   |
| FastAPI      | Backend API        | 
| Streamlit    | Frontend UI        |
| Pydantic     | Data validation    |
| Requests     | API communication  |
| Pickle       | Model serialization|

---

## 🚀 How to Run This Project

### 1️.Clone the repository
git clone https://github.com/Kelvinjohnson5249/INSURANCE_CATEGORY_PREDICTOR.git
cd INSURANCE_CATEGORY_PREDICTOR

2️. **Create & activate virtual environment**
    python -m venv venv
    venv\Scripts\activate

3️. **Install dependencies**
    pip install -r requirements.txt

4️. **Run FastAPI backend**
    uvicorn app:app --reload
    Backend runs at: http://127.0.0.1:8000

5️. **Run Streamlit frontend** (new terminal)
    streamlit run frontend.py
    Frontend runs at: http://localhost:8501


📌 API Endpoint
Method	Endpoint	Description
POST	/predict	Predict insurance premium category


👤 Author
Kelvin Johnson
📧 kevinjohnson5249@gmail.com
📍 New Delhi, India