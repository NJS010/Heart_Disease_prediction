# ❤️ Heart Disease Risk Prediction System

An end-to-end Machine Learning web application that predicts the risk of heart disease from clinical parameters using a **K-Nearest Neighbors (KNN)** classifier, served through **Streamlit**, containerized with **Docker**, and deployed on **Render**.

🔗 **Live Demo:** [https://heart-disease-prediction.onrender.com](https://heart-disease-prediction.onrender.com)  
*(Note: Hosted on Render's free tier; initial load may take ~45–60 seconds if the container is waking from sleep.)*

---

## 📌 Overview

Cardiovascular diseases are among the leading causes of mortality globally. This application provides an interactive clinical decision-support prototype where users enter 11 patient indicators—including age, resting blood pressure, serum cholesterol, resting ECG, and exercise-induced angina—to receive an instant binary risk classification along with class probability scores.

### Key Features
- **Interactive Web Interface:** Clean, responsive Streamlit UI with input validation bounds for numerical and categorical clinical attributes.
- **Deterministic Inference Pipeline:** Enforces strict feature alignment (`columns.pkl`) and feature standardization (`scaler.pkl`) before passing inputs to the trained classifier (`KNN_heart.pkl`).
- **Probability Estimation:** Displays both **Low Risk** and **High Risk** probability percentages alongside the final classification.
- **Production Containerization:** Multi-layer `python:3.12-slim` Docker image with pinned dependencies (`scikit-learn==1.8.0`) and dynamic port binding for zero-drift cloud deployment.

---

## 🏗️ Project Architecture

```text
Heart_Disease_prediction/
├── app.py                      # Streamlit web application & inference pipeline
├── Heart_Disease_Project.ipynb # Exploratory Data Analysis (EDA), preprocessing & model training
├── KNN_heart.pkl               # Serialized K-Nearest Neighbors classifier
├── scaler.pkl                  # Fitted StandardScaler for numerical feature normalization
├── columns.pkl                 # Ordered feature schema for one-hot encoded column alignment
├── requirements.txt            # Pinned Python production dependencies
├── Dockerfile                  # Production container specification
├── .dockerignore               # Build context exclusions
└── README.md                   # Project documentation
```

### Inference Workflow
1. **Input Collection:** Captures 6 numerical features (`Age`, `RestingBP`, `Cholesterol`, `FastingBS`, `MaxHR`, `Oldpeak`) and 5 categorical attributes (`Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, `ST_Slope`).
2. **One-Hot Encoding & Schema Alignment:** Dynamically constructs dummy variables and reindexes the DataFrame against `columns.pkl` (filling absent categories with `0`) to prevent feature-order mismatch.
3. **Standardization:** Applies the pre-fitted `StandardScaler` (`scaler.pkl`) so distance calculations in KNN are not dominated by high-magnitude features like cholesterol or blood pressure.
4. **Prediction:** Computes class prediction (`0` = Low Risk, `1` = High Risk) and probability estimates via `KNN_heart.pkl`.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python 3.12 |
| **Machine Learning** | `scikit-learn` (`KNeighborsClassifier`, `StandardScaler`), `pandas`, `numpy`, `joblib` |
| **Frontend / Serving** | Streamlit |
| **Containerization** | Docker (`python:3.12-slim`, `libgomp1`) |
| **Cloud Hosting** | Render Web Service |

---

## 🚀 Getting Started

### Option 1: Run with Docker (Recommended)

Ensure [Docker Desktop](https://www.docker.com/products/docker-desktop/) is running, then build and launch the container locally:

```bash
# 1. Clone the repository
git clone [https://github.com/NJS010/Heart_Disease_prediction.git](https://github.com/NJS010/Heart_Disease_prediction.git)
cd Heart_Disease_prediction

# 2. Build the Docker image
docker build -t heart-disease-knn:latest .

# 3. Run the container
docker run --rm -p 8501:8501 -e PORT=8501 heart-disease-knn:latest
```

Open `http://localhost:8501` in your browser.

---

### Option 2: Run Locally with Python Virtual Environment

```bash
# 1. Clone the repository
git clone [https://github.com/NJS010/Heart_Disease_prediction.git](https://github.com/NJS010/Heart_Disease_prediction.git)
cd Heart_Disease_prediction

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # On Windows PowerShell: .\.venv\Scripts\Activate.ps1

# 3. Install pinned dependencies
pip install --upgrade pip
pip install -r requirements.txt

# 4. Launch the Streamlit app
streamlit run app.py
```

---

## 🧪 Sample Test Cases

You can verify the application using these two representative patient profiles:

| Feature | High-Risk Profile (`1`) | Low-Risk Profile (`0`) |
| :--- | :--- | :--- |
| **Age** | `62` | `37` |
| **Sex** | `M` | `F` |
| **Chest Pain Type** | `ASY` | `ATA` |
| **Resting Blood Pressure** | `160` | `120` |
| **Cholesterol** | `286` | `215` |
| **Fasting Blood Sugar > 120 mg/dl** | `1` | `0` |
| **Resting ECG** | `LVH` | `Normal` |
| **Maximum Heart Rate** | `108` | `170` |
| **Exercise Induced Angina** | `Y` | `N` |
| **Oldpeak** | `2.5` | `0.0` |
| **ST Slope** | `Flat` | `Up` |

---

## ⚠️ Medical Disclaimer

This software is built for educational and portfolio demonstration purposes only. It is not a certified medical device and should not be used as a substitute for professional medical diagnosis, advice, or treatment.

---