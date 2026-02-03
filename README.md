# 🩺 Cancer Detection Web App

## 📌 Project Overview

This project is a Machine Learning based Cancer Detection system built using Python, Scikit-learn, and Streamlit.

The application predicts whether a tumor is:

- Malignant (Cancerous)
- Benign (Non-Cancerous)

based on 30 medical diagnostic features.

---

## 🚀 Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Streamlit
- Joblib

---

## 📊 Dataset

This project uses the Breast Cancer Wisconsin Dataset.

The dataset contains:
- 569 samples
- 30 numerical features
- Target classes:
  - 0 → Malignant
  - 1 → Benign

Features include:
- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave Points
- Symmetry
- Fractal Dimension

Each feature has mean, standard error (SE), and worst values.

---

## 🧠 Machine Learning Model

- Algorithm: Support Vector Classifier (SVC)
- Library: Scikit-learn
- Model saved using: joblib
- Model file: svc.joblib

---

## 🖥️ Web Application

The Streamlit web app allows users to:

- Enter 30 medical parameters
- Click the Predict button
- Get prediction result instantly

---

## 📂 Project Structure

