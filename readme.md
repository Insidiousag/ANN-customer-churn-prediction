# 🧠 Customer Churn Prediction using ANN

## 📌 Overview

This project focuses on predicting **customer churn** using an **Artificial Neural Network (ANN)** model. The goal is to identify customers who are likely to leave a service, enabling businesses to take proactive retention measures.

---

## 🚀 Problem Statement

Customer churn is a major challenge for businesses. Acquiring new customers is significantly more expensive than retaining existing ones.

This project builds a machine learning model that predicts whether a customer will churn based on their demographic and account-related features.

---

## 🛠️ Tech Stack

* **Python**
* **TensorFlow / Keras** (ANN Model)
* **Scikit-learn** (Preprocessing & Evaluation)
* **Pandas & NumPy** (Data Handling)
* **Pickle** (Model Serialization)
* **Flask** *(if used for deployment)*

---

## 📊 Dataset

* Dataset: `Churn_Modelling.csv`
* Contains customer details such as:

  * Credit Score
  * Geography
  * Gender
  * Age
  * Tenure
  * Balance
  * Number of Products
  * Estimated Salary

---

## ⚙️ Project Workflow

### 1️⃣ Data Preprocessing

* Handled categorical variables using:

  * Label Encoding (Gender)
  * One-Hot Encoding (Geography)
* Feature scaling using **StandardScaler**

### 2️⃣ Model Building (ANN)

* Input Layer
* Hidden Layers (ReLU activation)
* Output Layer (Sigmoid for binary classification)

### 3️⃣ Training

* Loss Function: Binary Crossentropy
* Optimizer: Adam
* Evaluation Metric: Accuracy

### 4️⃣ Model Saving

* Saved trained model and preprocessors:

  * `model.h5`
  * `scaler.pkl`
  * `label_encoder_gender.pkl`
  * `ohe.pkl`

---

## 🧪 Model Performance

* Achieves good accuracy in predicting churn
* Helps identify high-risk customers effectively

*(You can add exact accuracy here if asked in interview)*

---

## 📂 Project Structure

```
ANN project/
│
├── app.py
├── model.h5
├── scaler.pkl
├── ohe.pkl
├── label_encoder_gender.pkl
├── requirements.txt
├── Churn_Modelling.csv
├── experiments.ipynb
├── predictions.ipynb
└── README.md
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Insidiousag/ANN-customer-churn-prediction.git
cd ANN-customer-churn-prediction
```

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

---

## 💡 Key Highlights

* End-to-end ML pipeline (Preprocessing → Training → Deployment)
* Proper handling of categorical data
* Model persistence using Pickle
* Clean and reproducible project structure

---

## 🧠 What I Learned

* Building and tuning ANN models
* Feature engineering and preprocessing techniques
* Handling real-world structured datasets
* Model deployment basics

---

## 🚀 Future Improvements

* Hyperparameter tuning for better accuracy
* Add Streamlit/React frontend
* Deploy on cloud (AWS / Render / Railway)
* Add real-time prediction API

---

## 🤝 Contribution

Feel free to fork this repo and improve the model or UI!

---

## 📬 Contact

If you have any questions or suggestions, feel free to reach out!

---

⭐ If you found this project useful, consider giving it a star!
