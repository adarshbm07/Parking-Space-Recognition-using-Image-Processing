# Image Processing and Classification using Python

A Python-based image processing pipeline that performs image preprocessing, feature extraction, dimensionality reduction, and image classification using machine learning techniques.

---

## 📌 Project Overview

This project demonstrates a complete image processing workflow, starting from raw input images and ending with image classification. The pipeline includes grayscale conversion, histogram equalization, filtering, image enhancement, feature extraction, PCA-based dimensionality reduction, and SVM classification.

The project is implemented entirely in Python using OpenCV, NumPy, Scikit-image, Scikit-learn, and Tkinter.

---

## 🚀 Features

- Image Preprocessing
- Grayscale & Binary Conversion
- Histogram Equalization
- Spatial Filtering
- Noise Addition & Removal
- Image Enhancement (CLAHE & Sharpening)
- HOG Feature Extraction
- Histogram Feature Extraction
- PCA-Based Feature Reduction
- SVM Image Classification
- Simple GUI using Tkinter

---

## 🛠 Technologies Used

- Python 3.x
- OpenCV
- NumPy
- Pandas
- Scikit-image
- Scikit-learn
- Matplotlib
- Pillow (PIL)
- Tkinter
- Joblib

---

## 📂 Project Files

```
.
├── GUI.py
├── Grayscale & Binary.py
├── Histogram Equalization.py
├── Spatial Filtering.py
├── Noise Filter.py
├── Image Enhancement.py
├── Feature Extraction.py
├── Display Extracted.py
├── Reduced Set of Features.py
├── classification.py
└── README.md
```

---

## 🔄 Processing Pipeline

```
Input Images
      │
      ▼
Grayscale & Binary Conversion
      │
      ▼
Histogram Equalization
      │
      ▼
Spatial Filtering
      │
      ▼
Noise Filtering
      │
      ▼
Image Enhancement
      │
      ▼
Feature Extraction (HOG + Histogram)
      │
      ▼
PCA Feature Reduction
      │
      ▼
SVM Classification
```

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/adarshbm07/<repository-name>.git
```

Move into the project directory

```bash
cd <repository-name>
```

Install the required packages

```bash
pip install opencv-python numpy pandas matplotlib scikit-image scikit-learn pillow joblib
```

Or install using

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Run the GUI

```bash
python GUI.py
```

Or execute each module individually in the following order:

1. Grayscale & Binary.py
2. Histogram Equalization.py
3. Spatial Filtering.py
4. Noise Filter.py
5. Image Enhancement.py
6. Feature Extraction.py
7. Display Extracted.py
8. Reduced Set of Features.py
9. classification.py

---

## 📊 Machine Learning

- Feature Extraction using HOG
- Histogram-based Features
- Principal Component Analysis (PCA)
- Support Vector Machine (SVM) Classifier

---

## 📁 Dataset

This repository contains only the source code.

The dataset and generated output folders are not included because of their large size.

You can use your own image dataset by placing the images in the input directory and executing the processing pipeline.

---

## 📌 Future Improvements

- Deep Learning based Classification
- CNN Models
- Real-time Camera Support
- Model Performance Comparison
- Better GUI Interface
- Export Results to PDF

---

## 👨‍💻 Author

**Adarsha B M**

GitHub: https://github.com/adarshbm07

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
