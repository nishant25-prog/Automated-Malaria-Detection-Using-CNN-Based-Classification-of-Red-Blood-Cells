# 🧠 HemoCAM-Net  
### An Explainable CNN-Based Framework for Automated Malaria Detection from Red Blood Cell Images  

---

## 📌 Overview  
HemoCAM-Net is a deep learning-based project focused on the automated diagnosis of malaria using red blood cell (RBC) images. The model classifies cells as healthy or malaria-infected and provides interpretability using Grad-CAM.

---

## 🎯 Objectives  
- Develop a CNN model for RBC classification  
- Handle class imbalance  
- Improve robustness to noise and variability  
- Provide explainable AI using Grad-CAM  

---

## 🧪 Dataset  
- RBC images (Healthy & Infected)  
- Includes variability in lighting, shape, and quality  

---

## ⚙️ Methodology  

### Data Preprocessing  
- Resizing and normalization  
- Data augmentation  
- Noise reduction  

### Model  
- CNN with Conv, Pooling, Dropout, Dense layers  

### Training  
- Loss: Binary Cross-Entropy  
- Optimizer: Adam  

### Interpretability  
- Grad-CAM visualization  

---

## 🚀 Tech Stack  
- Python  
- TensorFlow / PyTorch  
- OpenCV  
- NumPy, Pandas  

---

## ▶️ How to Run  

```bash
git clone https://github.com/your-username/HemoCAM-Net.git
cd HemoCAM-Net
pip install -r requirements.txt
python src/train.py
```

---

## 👨‍💻 Author  
Nishant Bimra
