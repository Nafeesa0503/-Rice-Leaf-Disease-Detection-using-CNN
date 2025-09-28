# 🌾 Rice Leaf Disease Detection using CNN

## 📌 Project Overview  
This project applies **Deep Learning (CNN)** to classify rice leaf diseases into three categories:  
- **Bacterial Leaf Blight**  
- **Brown Spot**  
- **Leaf Smut**  

The goal is to assist farmers and agricultural experts by detecting diseases early and improving crop yield using AI-powered solutions.

---

## 📊 Dataset  
- Total images: **119**  
- Training images: **96**  
- Validation images: **23**  
- Image size: **128 × 128**  
- Preprocessing: Normalization, data augmentation  

---

## 🏗️ Methodology  
The Convolutional Neural Network (CNN) architecture includes:  
- **2 Conv2D + MaxPooling layers** for feature extraction  
- **Flatten layer** to convert features  
- **Dense layer (128 neurons, ReLU activation)**  
- **Output layer (Softmax activation)** for 3 classes  

The model was trained using:  
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Batch size:** 16  
- **Epochs:** 10  

---

## ✅ Results  
- **Training Accuracy:** ~97%  
- **Validation Accuracy:** ~87%  
- Model demonstrates strong generalization for disease detection.  

---

## 🛠️ Technologies Used  
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  

---

## 🚀 How to Run  
1. Clone this repository:  
   ```bash
   git clone https://github.com/Nafeesa0503/-Rice-Leaf-Disease-Detection-using-CNN.git
   cd -Rice-Leaf-Disease-Detection-using-CNN
