# Dog Breed Identification 🐕

This is a deep learning-powered web application I built to identify **120 different dog breeds** from images. It uses a Convolutional Neural Network (CNN) trained on the official Kaggle dataset, served via a **Flask** web interface.

I created this project to bridge the gap between training a model in a notebook and actually deploying it as a usable web app.

---

## 🚀 Project Overview

The core of this project is a CNN model trained via **supervised learning** on a dataset of over 10,000 labeled images. The app allows users to upload raw images, extracts features using the model, and displays the predicted breed along with a confidence score.

### Key Features
- **120 Breeds Supported:** Distinguishes between a wide variety of breeds using the Kaggle dataset.
- **Real-Time Prediction:** Upload any image to get an instant breed classification.
- **Deep Learning Core:** Built with **TensorFlow** and **Keras** for high accuracy.
- **Flask Deployment:** A lightweight, interactive web interface.

---

## 🛠️ Tech Stack

| Component | Details |
|-----------|---------|
| **Language** | Python |
| **Framework** | Flask |
| **ML Libraries** | TensorFlow, Keras, NumPy, Pandas |
| **Model Arch** | Convolutional Neural Network (CNN) |
| **Dataset** | [Kaggle Dog Breed Identification](https://www.kaggle.com/competitions/dog-breed-identification/data) |

---
## 📦 How to Run

### ✅ Requirements
- Python 3.8+
- Virtual environment (recommended)
- Dependencies listed in `requirements.txt`

### 🔧 Setup Instructions

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/abdulrehmandev/dog-breed-classifier.git](https://github.com/abdulrehmandev/dog-breed-classifier.git)
    cd dog-breed-classifier
    ```

2.  **Create & Activate Virtual Environment**
    ```bash
    python -m venv venv
    source venv/bin/activate   # On Windows use: venv\Scripts\activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the App**
    ```bash
    flask run
    ```


## 🧠 What I Learned

Building this helped me reinforce several key deep learning concepts:
- Designing and training CNNs for multi-class image classification.
- Handling data preprocessing and augmentation for real-world images.
- Integrating a machine learning model into a web application using Flask.
