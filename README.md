🩺 Diabetes Prediction Web App

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Flask](https://img.shields.io/badge/Flask-Web%20App-black)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)

A Flask-based machine learning web app that predicts diabetes risk from user health data in real time.  
This project uses multiple trained ML models to make accurate predictions through a clean, user-friendly interface.

---

🚀 Features

- 🌐 Interactive web form built with Flask and HTML templates  
- 🤖 Predicts diabetes risk using trained models:
  - Logistic Regression  
  - K-Nearest Neighbors (KNN)  
  - Random Forest  
  - Gradient Boosting  
- ⚙️ Scaled input data using a saved `scaler.pkl` file  
- 📊 Easy retraining via `train_model.py`  
- 🧠 Ready for deployment on Render, Railway, or Heroku  

---

🗂️ Project Structure

```text
diabetes-prediction-webapp/
├── app.py                     # Flask application entry point
├── train_model.py             # Script to train and save ML models
├── diabetes.csv               # Dataset used for model training
├── scaler.pkl                 # Scaler used for normalization
├── logistic_model.pkl         # Logistic Regression model
├── knn_model.pkl              # KNN model
├── rf_model.pkl               # Random Forest model
├── gb_model.pkl               # Gradient Boosting model
├── requirements.txt           # Project dependencies
├── templates/
│   └── index.html             # Web page (user input form)
└── README.md                  # Project documentation
```
---
## DEMO:

<img width="1606" height="687" alt="Screenshot 2026-07-13 222709" src="https://github.com/user-attachments/assets/a3abb175-7bcb-4916-a0ee-816664a7c723" />


## ⚙️ Installation & Setup

1. Clone the repository
   git clone https://github.com/ankitasingla27/diabetes-prediction-webapp.git
   cd diabetes-prediction-webapp
   
2. Install dependencies
pip install -r requirements.txt

3. Run the app
python app.py

4. Open in browser
http://127.0.0.1:5000

---

 🧩 Requirements
```text
Language: Python 3.x
Web Framework: Flask
Frontend: HTML5, Bootstrap
ML: scikit-learn, pandas, numpy
Model Persistence: joblib
```
## 🔮 Future Improvements

- Probability-based prediction with confidence scores
- Model performance comparison dashboard
- Data visualization for user inputs
- User authentication and prediction history
- Docker containerization
- Cloud deployment with CI/CD
- Integration with medical APIs
- Explainable AI using SHAP or LIME

---
## 📌 Applications

This project demonstrates concepts that are widely used in:

- Clinical decision support systems
- Healthcare analytics
- Predictive healthcare applications
- Medical data science
- AI-assisted diagnosis

> **Note:** This application is intended for educational and demonstration purposes only. It is **not** a substitute for professional medical advice or clinical diagnosis.

---

 💡 About

This project was built to explore machine learning in healthcare.
It demonstrates how predictive models can assist early diagnosis using accessible patient data.

---

🧑‍💻 Author

Ankita Singla
📍 Developer | AI & Robotics Enthusiast
```
