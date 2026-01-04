#  **Digit Clustering with K-Means & PCA**
### **Unsupervised Learning**

This project implements **K-Means and K-Means++ clustering** from scratch to group handwritten digit images. **Principal Component Analysis (PCA)** is applied to reduce dimensionality and improve clustering efficiency. Cluster quality is evaluated using standard unsupervised learning metrics.

---

## **Project Overview**

The goal of this project is to explore unsupervised learning techniques on high-dimensional image data. The implementation focuses on understanding how clustering algorithms work internally, without relying on pre-built ML libraries for the core logic.

The project includes:
- K-Means clustering implemented from scratch
- K-Means++ centroid initialization
- PCA for dimensionality reduction
- Cluster evaluation using homogeneity, completeness, and V-measure
- SSE (sum of squared errors) analysis

---

## **Key Features**

- Manual implementation of K-Means clustering  
- K-Means++ initialization strategy  
- PCA-based dimensionality reduction  
- SSE computation and convergence tracking  
- Evaluation using unsupervised clustering metrics  

---

##  **Technologies Used**

- **Python**
- **NumPy**
- **Matplotlib**
- **scikit-learn** (for evaluation metrics only)

---


## ▶️ **How to Run**

1. Install dependencies

pip install -r requirements.txt
2. Prepare dataset
Download the MNIST dataset and place the files inside the Data/ directory.

Dataset source:
http://yann.lecun.com/exdb/mnist/

3. Run the project
python Digit-Clustering.py
Or open the notebook:
jupyter notebook Digit-Clustering.ipynb
