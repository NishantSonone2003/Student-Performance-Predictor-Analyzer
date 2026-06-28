# 🎓 Student Performance Predictor Analyzer

A full-stack AI-powered web application that predicts student academic performance using Machine Learning. The system provides single and batch prediction, analytical insights, user authentication, and an AI chatbot to assist users.

---

## 🚀 Features

* Student Login & Registration
* Single Student Performance Prediction
* Batch Prediction using CSV Upload
* Machine Learning-based Prediction Model
* Performance Analytics Dashboard
* AI Chatbot Assistance
* REST API using FastAPI
* MongoDB Database Integration
* Responsive React Frontend

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Tailwind CSS
* CRACO
* JavaScript

### Backend

* FastAPI
* Python
* Scikit-learn
* Pandas
* NumPy
* Uvicorn

### Database

* MongoDB

### Machine Learning

* Scikit-learn
* Joblib

---

## 📁 Project Structure

```
Student-Performance-Predictor-Analyzer
│
├── backend
│   ├── server.py
│   ├── ml_model.py
│   ├── requirements.txt
│   └── Student_Performance.csv
│
├── frontend
│   ├── src
│   ├── public
│   └── package.json
│
├── tests
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/NishantSonone2003/Student-Performance-Predictor-Analyzer.git
```

### Backend

```bash
cd backend

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

uvicorn server:app --reload
```

### Frontend

```bash
cd frontend

npm install

npm start
```

---

## 📌 API Documentation

After starting the backend:

```
http://127.0.0.1:8000/docs
```

---

## 📊 Machine Learning Model

The project uses a supervised Machine Learning model trained on student performance data to predict academic outcomes.

---

## 🔮 Future Improvements

* Email Notifications
* Student Performance Reports
* Model Retraining
* Admin Dashboard
* Cloud Deployment
* Advanced Analytics

---

## 👨‍💻 Author

**Nishant Sonone**

GitHub:
https://github.com/NishantSonone2003

