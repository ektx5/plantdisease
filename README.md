# 🌿 AI Plant Disease Detector App

A full-stack, lightweight computer vision application built with Python and Streamlit to identify and classify plant leaf diseases.

## 🌟 Key Features

* **Interactive Streamlit Web Dashboard:** Clean, user-friendly UI allowing you to capture live pictures via webcam or upload image files directly.
* **Deep Learning Powered:** Utilizes a custom 3-layer Convolutional Neural Network (CNN) trained with TensorFlow/Keras to accurately classify 15 different plant diseases.
* **Image Segmentation Preprocessing:** Includes CV2-based HSV color thresholding masks to segment and extract the green leaf area, rejecting invalid photos.
* **Model Analytics Dashboard:** View detailed analytics of model performance including per-class F1 score, precision, recall, and a complete Confusion Matrix right from the web app.
* **Instant Treatment Suggestions:** Get instant actionable feedback and treatment solutions based on the predicted plant disease.

## 📂 Project Structure

```text
.
├── app.py                      # Main Streamlit web application
├── split_data.py               # Data splitting utility for train/test datasets
├── train.py                    # Script to train and output the CNN model
├── predict.py                  # CLI inference utility 
├── models/                     # Trained models (.h5) and configurations (.json)
├── model_stats.txt             # Model evaluation statistics
└── requirements.txt            # Python dependencies
```

## 🚀 Getting Started

### 1. Prerequisites
Install all required dependencies:
```bash
pip install -r requirements.txt
```

### 2. Run the Web Application
Start the Streamlit dashboard using your terminal:
```bash
streamlit run app.py
```

---
**Final Year Project - AI Driven Agronomy Analytics**
