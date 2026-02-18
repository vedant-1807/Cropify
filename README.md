# 🌿 Cropify – Agriculture Recommendation System

Harvestify is a Machine Learning and Deep Learning based web application that assists farmers and agricultural enthusiasts with:

* Crop Recommendation
* Fertilizer Suggestion
* Plant Disease Detection

The system demonstrates how AI can be applied to precision agriculture using predictive modeling and computer vision.

---

## ⚠ Disclaimer

This project is a proof of concept (POC).
The datasets used do not guarantee real-world agricultural accuracy.
This application should not be used for real farming decisions.

---

## 🏗 System Components

Harvestify is built using a multi-module AI architecture:

### 1️⃣ Data Processing Layer

* Preprocessing of soil nutrient and environmental data
* Image preprocessing and augmentation for plant disease detection
* Feature scaling and encoding for ML models

### 2️⃣ Machine Learning Layer

* **XGBoost Classifier** for crop recommendation
* Nutrient analysis logic for fertilizer suggestions
* Trained on structured agricultural datasets

### 3️⃣ Deep Learning Layer

* **ResNet (Transfer Learning)** for plant disease classification
* Fine-tuned on plant leaf image dataset
* High-performance multi-class classification

### 4️⃣ Application Layer

* Flask-based backend for model serving
* REST-style request handling
* Real-time prediction responses

### 5️⃣ User Interface Layer

* HTML, CSS, Bootstrap frontend
* Form-based soil input system
* Image upload functionality for disease detection

---

## 🚀 Features

### 1️⃣ Crop Recommendation

* Input soil nutrient values (N, P, K), temperature, humidity, pH, and rainfall
* Predicts the most suitable crop to grow

### 2️⃣ Fertilizer Recommendation

* Input soil nutrient levels and crop type
* Suggests which nutrients are deficient or in excess
* Recommends appropriate fertilizer adjustments

### 3️⃣ Plant Disease Detection

* Upload an image of a plant leaf
* Detects crop type and disease (if present)
* Provides basic information and preventive suggestions

---

## 📊 Datasets Used

* Crop Recommendation Dataset (Kaggle)
* Fertilizer Suggestion Dataset (Custom Processed)
* Plant Disease Dataset (New Plant Diseases Dataset – Kaggle)

---

## 🛠 Tech Stack

### Backend

* Python
* Flask

### Machine Learning

* Scikit-learn
* XGBoost
* NumPy
* Pandas

### Deep Learning

* PyTorch
* ResNet (Transfer Learning)

### Frontend

* HTML
* CSS
* Bootstrap
* JavaScript

---

## 🌱 Supported Crops (Disease Detection)

* Apple
* Blueberry
* Cherry
* Corn
* Grape
* Pepper
* Orange
* Peach
* Potato
* Soybean
* Strawberry
* Tomato
* Squash
* Raspberry

---

## ▶️ How to Run Locally

### 1️⃣ Clone the Repository

```
git clone https://github.com/yourusername/Harvestify.git
cd Harvestify
```

### 2️⃣ Create Virtual Environment

```
conda create -n harvestify python=3.8
conda activate harvestify
```

### 3️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 4️⃣ Run the Application

```
python app.py
```

Open the local server URL shown in the terminal.

---

## 🧠 Project Highlights

* End-to-end ML pipeline integration
* Transfer Learning with ResNet for plant disease detection
* Flask-based web deployment
* Practical application of AI in agriculture
* Multi-model system in a single web platform

---

## 📌 Future Improvements

* Improve frontend UI/UX
* Expand dataset for better generalization
* Add real-time weather integration
* Modularize training and deployment pipeline
* Deploy on cloud infrastructure

