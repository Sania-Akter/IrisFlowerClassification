
# 🌸 Iris Flower Classification using Machine Learning

This project implements a **machine learning model** to classify Iris flowers into three species — *Setosa*, *Versicolor*, and *Virginica* — based on petal and sepal measurements.  
It also includes visualization of **ROC curves** for evaluating multiclass performance.

---

## 📘 Project Overview

The **Iris dataset** is one of the most popular datasets in machine learning.  
In this project, we:
- Load and preprocess the Iris dataset  
- Encode species labels numerically  
- Train a Logistic Regression classifier  
- Evaluate model performance  
- Visualize **ROC curves** for all three classes  

---

## 🧠 Dataset Information

- **Dataset**: [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris)
- **Features**:
  - Sepal length (cm)
  - Sepal width (cm)
  - Petal length (cm)
  - Petal width (cm)
- **Target Classes**:
  - `0`: Setosa  
  - `1`: Versicolor  
  - `2`: Virginica  

---

## ⚙️ Technologies Used

- Python 🐍  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  
- Jupyter Notebook  

---

## 🚀 Steps in the Notebook

1. **Importing Libraries**
2. **Loading the Iris Dataset**
3. **Data Preprocessing**
   - Encoding target labels (0, 1, 2)
4. **Splitting the Data**
   - Training and test sets
5. **Model Training**
   - Logistic Regression (multiclass)
6. **Model Evaluation**
   - Accuracy Score
   - Confusion Matrix
7. **ROC Curve Visualization**
   - For all 3 classes (One-vs-Rest approach)

---

## 📊 Example ROC Curve Output

The notebook includes code for plotting ROC curves for all three Iris species:

```python
for i, color, label in zip(range(3), ['r', 'g', 'b'], ['Setosa', 'Versicolor', 'Virginica']):
    fpr, tpr, _ = roc_curve(y_test_bin[:, i], y_score[:, i])
    plt.plot(fpr, tpr, lw=2, color=color, label=f"{label} (AUC = {auc(fpr, tpr):.2f})")
| Metric     | Value               |
| ---------- | ------------------- |
| Accuracy   | ~97%                |
| Classes    | 3                   |
| Classifier | Logistic Regression |
| ROC AUC    | Displayed per class |
