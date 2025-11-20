
# **MNIST Digit Classification – Machine Learning & CNN Models**

This project focuses on classifying handwritten digits (0–9) from the **MNIST dataset** using a combination of traditional **Machine Learning models** and a **Convolutional Neural Network (CNN)**.
It includes complete **data preprocessing**, **model training**, **visual evaluation**, **metric comparison**, and **Kaggle-style submission file generation**.

---

## 📂 **Dataset Overview**

The dataset contains grayscale images of handwritten digits, each originally sized **28×28 pixels** and flattened into **784 features**.

### **Dataset Shapes (from execution output)**

```
Full train dataset shape: (42000, 785)
Test dataset shape:       (28000, 784)
Sample submission shape:  (28000, 2)

After train–validation split:
Training set:   (33600, 784) (33600,)
Validation set: (8400, 784)  (8400,)
```

* **train.csv** → 784 pixel columns + 1 label
* **test.csv** → 784 pixel columns
* **sample_submission.csv** → Kaggle submission format

---

## 🛠️ **Project Workflow**

### **1️⃣ Data Loading & Preprocessing**

* Load all CSV files using pandas
* Normalize pixel values by scaling from 0–255 to 0–1
* Split training data into **80% training** and **20% validation**

### **2️⃣ Machine Learning Models**

The following models were trained and evaluated:

#### ✔ Logistic Regression

#### ✔ Random Forest Classifier

#### ✔ K-Nearest Neighbors (KNN)

For each model:

* Training on normalized features
* Prediction on validation set
* Metrics computed:

  * **Accuracy**
  * **Precision (macro)**
  * **Recall (macro)**
  * **F1-score (macro)**
* Bar chart visualization for performance

### **3️⃣ Deep Learning Model – Convolutional Neural Network (CNN)**

A CNN is built using Keras with the following layers:

* Conv2D + ReLU
* MaxPooling2D
* Conv2D + ReLU
* MaxPooling2D
* Flatten
* Dense (128 units)
* Dropout (0.5)
* Output Dense layer (10 classes, softmax)

Data reshaped into **28×28×1** format, and labels one-hot encoded.

### **4️⃣ Model Comparison**

All metrics for all models are combined into a single comparison table and a grouped bar chart.

### **5️⃣ Final Submission**

The CNN predicts the labels for the **test set**, and a submission file is created:

```
submission_cnn.csv
```

---

## 📊 **Evaluation Metrics**

Each model is evaluated on:

* **Accuracy**
* **Precision (Macro Average)**
* **Recall (Macro Average)**
* **F1-score (Macro Average)**

A combined graph visually compares the performance of all ML models and the CNN.

---

## 📁 **Generated Files**

| File                 | Description                               |
| -------------------- | ----------------------------------------- |
| `submission_cnn.csv` | Final Kaggle submission file              |
| Model bar charts     | Visual comparison of metrics              |
| CNN training history | Accuracy & loss displayed during training |

---

## 📦 **Installation & Requirements**

### **Install Packages**

```bash
pip install pandas scikit-learn tensorflow matplotlib numpy
```

### **Dataset Placement**

Make sure the following files are in the project directory:

```
train.csv
test.csv
sample_submission.csv
```

### **Run the Code**

```bash
python mnist_classification.py
```

---

## 🚀 **Results Summary**

* Traditional ML models perform well for basic classification.
* The **CNN achieves the highest overall performance** due to its spatial understanding of image data.
* CNN output is used to generate the final submission file.

---

## 🔮 **Future Enhancements**

* Add **data augmentation** for improved CNN accuracy
* Hyperparameter tuning (GridSearch, RandomSearch)
* Try advanced architectures (LeNet-5, ResNet, DenseNet)
* Implement early stopping & learning rate scheduling

---



## 📜 **License**

This project is released under the **MIT License**.


