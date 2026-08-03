# Bridge-Crack-Detector-System
A Deep learning model for Deck  bridges Crack detection 


## Overview
This project provides an automated Computer Vision solution for identifying structural defects in concrete bridge decks. Utilizing deep transfer learning, the system performs binary image classification to distinguish between **Cracked** and **Uncracked** concrete surfaces in real time.

* **Live Interactive Web Application:** [https://bridge-crack-detector-system1.streamlit.app]

---

## 1. Problem Statement & Real-World Application

### Structural Health Monitoring Challenges
Manual inspection of civil infrastructure—specifically bridge decks and concrete roadways—is time-consuming, costly, and presents significant safety hazards to field personnel. Early-stage micro-cracks are often difficult to detect visually, yet they allow water and corrosive elements to seep into structural reinforcement, leading to catastrophic structural failures if left unmanaged.

### Automated Computer Vision Solution
This project automates structural health monitoring by deploying a lightweight deep-learning classification pipeline:
* **Safety & Efficiency:** Replaces high-risk visual inspections with rapid photo-based evaluation.
* **Early Detection:** Identifies micro-cracks and surface degradation early, allowing for preventive maintenance.
* **Scalable Monitoring:** Can be integrated with mobile devices, inspection drones, or robotic crawlers for automated infrastructure scanning.

---

## 2. Model Architecture & Performance Results

### Technology & Framework
* **Framework:** TensorFlow / Keras (Python)
* **Base Architecture:** MobileNetV2 (Transfer Learning pre-trained on ImageNet)
* **Classifier Head:** Global Average Pooling 2D + Dense Layer with Sigmoid Activation
* **Optimization Strategy:** Binary Cross-Entropy Loss function optimized with Adam optimizer

### Evaluation & Metrics
The model was trained and evaluated on concrete deck image samples, yielding the following performance metrics:
* **Accuracy:** ~95%
* **Precision:** High precision reducing false positive alerts on uncracked concrete
* **Recall:** Optimized recall to ensure micro-cracks are reliably detected
* **F1-Score:** Strong overall balance across both Cracked and Uncracked classes

---

## 3. Local Setup & Execution Instructions

Follow these step-by-step instructions to clone, set up, and run the project locally on your machine.

### Prerequisites
* Python 3.11
* Git installed

### Step 1: Clone the Repository
```bash
git clone [https://github.com/YourUsername/concrete-crack-detection.git](https://github.com/YourUsername/concrete-crack-detection.git)
cd concrete-crack-detection
```

### Step 2: Create and activate a virtual environment

### Step 3: Install required dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Run interactive web application
```bash
streamlit run app.py
```

## 4. Repository Structure
```bash
concrete-crack-detection/
├── dataset/                  # Dataset folder (Ignored by Git)
├── app.py                    # Streamlit Web Application Interface
├── new_model_2.h5            # Trained MobileNetV2 Model Weights
├── requirements.txt          # Python Dependency List
├── Notebooks/                # Rules for excluding unnecessary files
└── README.md                 # Project Documentation
```
