# 🧠 Machine Learning with ChatGPT: Image Classification Model

## 📌 Project Overview

This project implements an **Image Classification Model** using deep learning techniques to recognize handwritten digits (0–9). The model is built using a **Convolutional Neural Network (CNN)** and trained on the **MNIST dataset**.

The goal is to understand how machines can learn visual patterns and accurately classify images.

---

## 🧠 Methodology

1. Load the MNIST dataset  
2. Preprocess the image data (reshape, normalize)  
3. Convert labels into one-hot encoding  
4. Build a CNN model using Keras  
5. Train the model with training and validation data  
6. Evaluate model performance on test data  
7. Visualize predictions and errors  
8. Generate confusion matrix and classification report  

---

## 📥 Input

The dataset used is **MNIST**, which contains:

- 60,000 training images  
- 10,000 test images  
- Grayscale images (28 × 28 pixels)  
- Labels from 0 to 9  

---

## 📤 Output

- Predicted digit labels (0–9)  
- Model accuracy and loss values  
- Visualizations:
  - Training vs Validation loss graph  
  - Correct & incorrect predictions  
  - Confusion matrix  

---

## ⚙️ Techniques Used

- Convolutional Neural Networks (CNN)  
- Image normalization  
- One-hot encoding  
- Dropout for regularization  
- Softmax activation for classification  

---

## 📈 Results & Observations

- The CNN model achieves high accuracy on handwritten digit classification  
- Model generalizes well with validation data  
- Incorrect predictions help identify edge cases  
- CNN performs significantly better than traditional ML methods for image tasks  

---

## 🛠 Technologies Used

- Python  
- NumPy  
- Keras / TensorFlow  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## ▶️ How to Run the Project

1. Install dependencies:

```bash
pip install numpy tensorflow keras matplotlib seaborn scikit-learn
