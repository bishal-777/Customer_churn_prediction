# 🧠 Customer Churn Prediction using Artificial Neural Networks (ANN)

This project is a simple implementation of a **Customer Churn Prediction** model using an **Artificial Neural Network (ANN)** built with TensorFlow/Keras.  
It was developed primarily as a **learning exercise** to understand the basic concepts of neural networks — including data preprocessing, model building, training, and evaluation.

---

## 📘 Project Overview

Customer churn refers to when customers stop doing business with a company.  
Predicting churn helps companies take proactive measures to retain customers.

This notebook demonstrates:
- Loading and preparing a real-world dataset.
- Preprocessing using feature scaling.
- Building and training a basic neural network from scratch using Keras.
- Evaluating model performance.

> ⚠️ Note: This project focuses on learning **ANN fundamentals**, not on extensive EDA or hyperparameter optimization.

---

## 🧩 Technologies Used

- **Python 3**
- **NumPy** and **Pandas** — data manipulation and analysis  
- **Matplotlib** and **Seaborn** — data visualization  
- **Scikit-learn** — preprocessing and evaluation  
- **TensorFlow / Keras** — neural network model building  

---

## 📂 Dataset

The dataset used is `Churn_Modelling.xls`, which contains customer information such as:
- Credit score, geography, gender  
- Age, tenure, balance  
- Number of products, estimated salary  
- Whether the customer exited (churned)

The target variable is **`Exited`**, where:
- `1` → Customer left the bank  
- `0` → Customer stayed

---

## 🧱 Model Architecture

A simple **feedforward neural network (ANN)**:

| Layer | Type         | Units | Activation |
|-------|---------------|-------|-------------|
| Input | Dense (11 features) | — | — |
| Hidden 1 | Dense | 11 | ReLU |
| Hidden 2 | Dense | 11 | ReLU |
| Output | Dense | 1 | Sigmoid |

- **Loss function:** Binary Crossentropy  
- **Optimizer:** Adam  
- **Metric:** Accuracy  

---

## 📊 Results

The ANN achieves a reasonable accuracy on the test set, demonstrating the power of neural networks in classification tasks — even with minimal tuning.

> Visualization and EDA were kept minimal to focus on ANN concepts.

---

## 🧑‍💻 Author

**Bishal Giri**  
Learning deep learning and AI by building hands-on projects.

