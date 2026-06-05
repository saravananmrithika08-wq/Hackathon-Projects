# RetinaGuard AI 🩺

## 🎯 Problem Statement
Diabetic retinopathy is a leading cause of blindness worldwide. 
Early detection is critical but requires specialist ophthalmologists 
who are not always accessible. An automated AI screening tool can 
bridge this gap in healthcare.

---

## 💡 Our Solution
An AI-powered retinal disease detection system that:
- Analyses fundus (retinal) images automatically
- Classifies severity of diabetic retinopathy
- Generates Grad-CAM heatmaps to show which areas the model focused on
- Provides results via a clean Streamlit web interface

---

## 🧠 Technical Approach

### Model Architecture
- **Base Model:** EfficientNet-B3 (pretrained on ImageNet)
- **Task:** Multi-class classification of retinal disease severity
- **Explainability:** Grad-CAM visualisation to highlight affected regions

### Pipeline
1. Input: Fundus retinal image
2. Preprocessing: Resize, normalize, augment
3. Model: EfficientNet-B3 classification
4. Output: Disease severity + Grad-CAM heatmap
5. Interface: Streamlit dashboard

---

## 📊 Disease Classes
| Class | Description |
|-------|-------------|
| 0 | No Diabetic Retinopathy |
| 1 | Mild DR |
| 2 | Moderate DR |
| 3 | Severe DR |
| 4 | Proliferative DR |

---

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Deep Learning:** TensorFlow, Keras
- **Model:** EfficientNet-B3
- **Explainability:** Grad-CAM
- **Interface:** Streamlit
- **Image Processing:** OpenCV, NumPy, Matplotlib

---

## 🏆 Event
- **Type:** 24-Hour Hackathon
- **Team:** Biomedical Engineering Students
- **College:** Easwari Engineering College, Anna University

---

## 📌 Clinical Significance
Early detection of diabetic retinopathy can prevent blindness in 
millions of diabetic patients. This tool demonstrates how AI can 
assist clinicians in resource-limited settings where specialist 
access is scarce.

---

## 👩‍💻 Built By
Mrithika S — Biomedical Engineering, Easwari Engineering College
