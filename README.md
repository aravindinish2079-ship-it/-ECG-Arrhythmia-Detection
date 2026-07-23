# ❤️ ECG Arrhythmia Detection using Deep Learning

<div align="center">

# 🫀 Intelligent ECG Heartbeat Classification using Convolutional Neural Networks (CNN)

A Deep Learning-based web application that automatically classifies ECG heartbeat signals into five clinically significant arrhythmia categories using Convolutional Neural Networks (CNN). The application provides real-time predictions, ECG waveform visualization, and confidence scores through an interactive Streamlit interface.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=for-the-badge&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-DeepLearning-red?style=for-the-badge&logo=keras)
![Streamlit](https://img.shields.io/badge/Streamlit-WebApp-FF4B4B?style=for-the-badge&logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

# 📖 Overview

Electrocardiography (ECG) is one of the most widely used diagnostic techniques for identifying cardiovascular disorders. Manual interpretation of ECG signals is often time-consuming and requires specialized clinical expertise. This project presents a Deep Learning solution capable of automatically classifying heartbeat signals into different arrhythmia categories with high accuracy.

The model has been trained using the **MIT-BIH Arrhythmia Dataset** and deployed as an interactive **Streamlit Web Application**, allowing users to visualize heartbeat signals and obtain real-time predictions.

---

# 🎯 Objectives

- Develop a robust Deep Learning model for ECG heartbeat classification.
- Automate arrhythmia detection using one-dimensional ECG signals.
- Build an interactive web application for real-time inference.
- Visualize heartbeat waveforms alongside prediction results.
- Demonstrate the practical application of Artificial Intelligence in healthcare.

---

# ✨ Features

- ✅ Deep Learning-based ECG heartbeat classification
- ✅ Real-time heartbeat prediction
- ✅ Interactive Streamlit interface
- ✅ ECG waveform visualization
- ✅ Prediction confidence scores
- ✅ True vs Predicted class comparison
- ✅ Five-class heartbeat classification
- ✅ User-friendly interface

---

# 📂 Dataset

**Dataset Name:** ECG Heartbeat Categorization Dataset

**Source:** Kaggle (Derived from MIT-BIH Arrhythmia Database)

## Dataset Information

| Feature | Value |
|----------|-------|
| Total Samples | 109,446 |
| ECG Length | 187 Signal Points |
| Classes | 5 |
| Data Format | CSV |
| Original Dataset | MIT-BIH Arrhythmia Database |

---

# ❤️ Heartbeat Classes

| Class | Heartbeat Type |
|-------|----------------|
| 0 | Normal Beat |
| 1 | Supraventricular Ectopic Beat |
| 2 | Ventricular Ectopic Beat |
| 3 | Fusion Beat |
| 4 | Unknown Beat |

---

# 🧠 Deep Learning Architecture

```
Input ECG Signal (187 Samples)
          │
          ▼
     Conv1D Layer
          │
Batch Normalization
          │
      ReLU Activation
          │
     MaxPooling1D
          │
     Conv1D Layer
          │
Batch Normalization
          │
     MaxPooling1D
          │
        Flatten
          │
     Dense Layer
          │
       Dropout
          │
 Softmax Output Layer
          │
          ▼
Heartbeat Classification
```

---

# 🔄 Workflow

```
ECG Dataset
     │
     ▼
Data Preprocessing
     │
     ▼
Train-Test Split
     │
     ▼
CNN Model Development
     │
     ▼
Model Training
     │
     ▼
Model Evaluation
     │
     ▼
Model Saving
     │
     ▼
Streamlit Deployment
```

---

# 💻 Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Web Framework | Streamlit |

---

# 📊 Model Output

For each ECG heartbeat, the application displays:

- Predicted Heartbeat Class
- True Heartbeat Class
- Prediction Probability
- ECG Signal Plot
- Sample Index
- Confidence Score

---

# 🖥️ Application Preview

## Home Page

- Interactive heartbeat selection
- Real-time prediction
- ECG visualization

## Prediction Panel

- Predicted Class
- Actual Class
- Class Probabilities
- Heartbeat Signal Plot

> **Replace the following with screenshots from your application**

```markdown
![Home](images/home.png)

![Prediction](images/prediction.png)
```

---

# 📁 Project Structure

```
ECG-Arrhythmia-Detection/
│
├── app.py
├── ECG_Arrhythmia_Detection.ipynb
├── model.keras
├── requirements.txt
├── README.md
│
├── Dataset/
│   ├── mitbih_train.csv
│   └── mitbih_test.csv
│
├── Images/
│   ├── home.png
│   ├── prediction.png
│   └── waveform.png
│
└── Saved_Model/
    └── ecg_model.keras
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/ECG-Arrhythmia-Detection.git

cd ECG-Arrhythmia-Detection
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Application

```bash
streamlit run app.py
```

---

# 📈 Future Enhancements

- CNN + LSTM Hybrid Architecture
- Transformer-based ECG Classification
- Explainable AI (Grad-CAM / SHAP)
- Multi-lead ECG Support
- Real-time ECG Monitoring
- REST API Development
- Cloud Deployment
- Mobile Application
- Clinical Report Generation

---

# ⚠️ Disclaimer

This project is developed **for educational and research purposes only**. It is **not intended for clinical diagnosis** or medical decision-making. Always consult qualified healthcare professionals for medical advice.

---

# 👨‍💻 Author

## **P. Aravind**

**Artificial Intelligence & Data Science Student**

### Areas of Interest

- Deep Learning
- Healthcare AI
- Medical Signal Processing
- Machine Learning
- Data Science
- Computer Vision

---

# 🙏 Acknowledgements

This project was made possible through the following open-source resources:

- MIT-BIH Arrhythmia Database
- PhysioNet
- Kaggle
- TensorFlow
- Keras
- Streamlit
- Scikit-learn

---

# 📜 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project with proper attribution.

---

<div align="center">

## ⭐ If you found this project helpful, please consider giving it a Star!

### Made with ❤️ by **P. Aravind**

</div>
