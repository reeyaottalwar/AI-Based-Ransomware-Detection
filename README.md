# 🤖 AI-Based Ransomware Detection 🛡️

## **Stop Threats Before They Start. Powered by Comparative Machine Learning.**

-----

In the escalating war against cybercrime, relying on a single defense mechanism is a risk. This project offers a comprehensive analysis and implementation of multiple high-performance Machine Learning models to find the **ultimate sentinel** for detecting malicious executable files.

We designed a proactive solution that identifies ransomware based on its static DNA, allowing for instant classification *before* any damage occurs.

## 🧠 The Intelligent Workflow

Our approach is rooted in rigorous data science, focused on finding the most effective model for this critical security task.

### **Data & Preprocessing**

We utilized **Static PE Header Features** from the `StaticData.csv` dataset, ensuring the model learns from the intrinsic, static properties of the executable files.

  * **Feature Engineering**: We transformed raw metadata using advanced techniques, including **One-Hot Encoding** for the `Machine` type and creating a powerful interaction term (`Debug_Resource_Interaction`) to reveal hidden security patterns.
  * **Data Integrity**: The input data was confirmed to be clean (zero null values) and the target variable showed an "Acceptable - Balanced" class distribution, ready for robust modeling.

### **Model Showdown**

The core implementation (`Implementation.ipynb`) meticulously tests and tunes five different models to determine the highest-performing classifier for ransomware detection:

| Model Type | Purpose |
| :--- | :--- |
| **Gradient Boosting** | **LightGBM** and **XGBoost** for state-of-the-art predictive power. |
| **Tree-Based** | **Random Forest** for high-speed, robust feature handling. |
| **Ensemble** | A **Voting Classifier** combining the strengths of multiple models. |
| **Baseline** | **Logistic Regression** for comparative performance assessment. |

## 🚀 The Results: Near-Perfect Detection

After extensive hyperparameter tuning using Grid Search and rigorous cross-validation, the boosting models delivered phenomenal performance on the unseen test set:

| Model | Accuracy (%) | F1 Score (%) | ROC AUC (%) |
| :--- | :--- | :--- | :--- |
| **LightGBM** | 99.63 | 99.58 | **99.98** |
| **XGBoost** | 99.62 | 99.57 | 99.98 |
| **Random Forest** | 99.60 | 99.54 | 99.96 |
| **Ensemble (Voting)** | 99.58 | 99.52 | 99.91 |
| **Logistic Regression** | 87.16 | 83.85 | 96.25 |

The **LightGBM** and **XGBoost** models emerged as the clear winners, demonstrating exceptional capability to distinguish between benign and malicious files with **\>99.6% Accuracy** and near-perfect **ROC AUC scores (\>99.97%)**.

-----

## ⚙️ Project Setup

### **Tech Stack**

This project utilizes core libraries for high-performance machine learning:

  * `numpy`
  * `pandas`
  * `scikit-learn`
  * `lightgbm`
  * `xgboost`

### **Get Started**

1.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```
2.  **Run the Analysis**
    Execute the `Implementation.ipynb` notebook to reproduce the data cleaning, feature engineering, model tuning, and performance comparison detailed above.
    ```bash
    jupyter notebook Implementation.ipynb
    ```

-----

> **Authors** | *Reeya Ottalwar, Lithiga Jayaprakash, Geetika Saini, Kriti Upadhyay, Animesh Naroliya *
