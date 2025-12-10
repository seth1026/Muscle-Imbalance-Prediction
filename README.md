# 🏋️‍♂️ Muscle Imbalance Prediction
A machine learning and signal-analysis project designed to estimate muscular imbalance using surface EMG (sEMG) activity and strength indicators such as One-Repetition Max (1RM) scores. The goal is to build a non-invasive system capable of identifying asymmetries between left–right or agonist–antagonist muscle groups.

---

## 📌 Project Overview
Muscle imbalance can influence movement quality, performance efficiency, and injury risk. This project analyzes sEMG activation patterns along with strength-assessment metrics to extract meaningful imbalance indicators and model their relationship to physical asymmetry.

The system integrates:
- sEMG preprocessing  
- Frequency-domain signal analysis  
- Energy-band feature extraction  
- Imbalance ratio calculations  
- Machine learning–based classification  
- Statistical thresholding methods  

---

## 🧠 Methodology
### **1. sEMG Preprocessing**
Signals are segmented, filtered, and normalized to ensure clean, comparable activity profiles across muscles and repetitions.

### **2. Frequency-Domain Feature Extraction**
Using Welch’s PSD method, the system computes spectral energies across physiological or uniform frequency bands, capturing activation intensity and distribution patterns.

### **3. Imbalance Feature Engineering**
Left–right and paired-muscle asymmetry metrics are derived using ratio-based formulations, enabling translation of raw sEMG signals into imbalance indicators.

### **4. Machine Learning Models**
Classical ML algorithms and threshold-based statistical models are implemented to classify whether a subject exhibits measurable muscular imbalance. Each approach focuses on explainability, simplicity, and consistency across subjects.

---

## 🎯 Applications
This work is relevant for:
- Physiotherapy and rehabilitation  
- Sports science and performance analytics  
- Early imbalance screening  
- Biomechanics and movement assessments  
- Personalized training recommendation systems  

---

## 👥 Contributors
- **Nikhil Seth**  
- **Unnati Agarwal**

---

## 📝 License
MIT License — open for use and modification.
