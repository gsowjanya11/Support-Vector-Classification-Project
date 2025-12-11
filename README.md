# 🧠 Support Vector Classification with Circle Data

## 📌 Overview
This project demonstrates how to:
1. Generate synthetic data using **`numpy.linspace`** based on the circle equation:
   

\[
   x^2 + y^2 = 10
   \]


2. Train a **Support Vector Classifier (SVC)** from `scikit-learn`.
3. Compare the performance of different **kernel functions** (`linear`, `poly`, `rbf`, `sigmoid`).
4. Visualize decision boundaries for each kernel.

---

## 📂 Project Workflow

### 1. Data Generation
- Used `numpy.linspace` to generate evenly spaced values for \(x\).
- Computed \(y\) using:
  

\[
  y = \sqrt{10 - x^2}
  \]


- This represents the **upper semicircle** of a circle centered at the origin with radius \(\sqrt{10}\).
- Labels (`y_class`) were assigned to points depending on their position (e.g., above or below the x-axis).

### 2. Support Vector Classification
- Implemented using `sklearn.svm.SVC`.
- Trained models with different kernels:
  - **Linear**
  - **Polynomial**
  - **Radial Basis Function (RBF)**
  - **Sigmoid**

### 3. Visualization
- Plotted decision boundaries for each kernel using `matplotlib`.
- Compared how each kernel separates circular data.

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/svc-circle-demo.git

