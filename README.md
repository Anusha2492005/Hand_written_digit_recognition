

# **MNIST Digit Classification – ML & Deep Learning Models**

This project implements multiple machine learning and deep-learning models to classify handwritten digits from the **MNIST dataset**.
It includes **Logistic Regression, Random Forest, KNN, and a CNN**, along with detailed evaluation metrics and comparison visualizations.

---

## 📂 **Project Structure**

```
├── train.csv
├── test.csv
├── sample_submission.csv
├── submission_cnn.csv
├── mnist_classification.ipynb / .py
└── README.md
```

---

## 📘 **Description**

This project loads and preprocesses MNIST digit images, trains multiple ML models, evaluates them using standard metrics, and builds a high-accuracy **Convolutional Neural Network (CNN)** for final predictions.

The project includes:

* Data loading, preprocessing, and normalization
* Train/validation split
* Training:

  * Logistic Regression
  * Random Forest
  * K-Nearest Neighbors (KNN)
  * Convolutional Neural Network (CNN)
* Evaluation metrics:

  * Accuracy
  * Precision
  * Recall
  * F1-score
* Bar charts for performance visualization
* Comparison table of all models
* Test predictions & submission file generation

---

## 📊 **Dataset Info**

| Dataset              | Shape        |
| -------------------- | ------------ |
| Train dataset        | (42000, 785) |
| Test dataset         | (28000, 784) |
| Sample submission    | (28000, 2)   |
| Training set split   | (33600, 784) |
| Validation set split | (8400, 784)  |

---

## 🚀 **Models Implemented**

### **1️⃣ Logistic Regression**

* Multinomial logistic regression
* Uses pixel-normalized features
* Metrics visualized with bar plot

### **2️⃣ Random Forest Classifier**

* 100 estimators
* Parallel training using `n_jobs=-1`
* Metrics + bar plot

### **3️⃣ K-Nearest Neighbors**

* K=5
* Distance-based classification
* Metrics + bar plot

### **4️⃣ Convolutional Neural Network (CNN)**

Architecture:

* Conv2D → ReLU
* MaxPooling
* Conv2D → ReLU
* MaxPooling
* Dense layer with dropout
* Output softmax (10 classes)

Trained for 10 epochs, can be increased for better accuracy.

---

## 📈 **Evaluation Metrics**

Each model is evaluated using:

* **Accuracy**
* **Precision (macro)**
* **Recall (macro)**
* **F1-score (macro)**

A final comparison bar chart visualizes performance of all models together.

---

## 📁 **Generated Output**

* `submission_cnn.csv` — final Kaggle-format prediction file
* Performance graphs for each model
* Model comparison DataFrame printed in console

---

## 🧪 **How to Run the Code**

### **1️⃣ Install Dependencies**

```bash
pip install pandas scikit-learn matplotlib tensorflow
```

### **2️⃣ Place the dataset files**

Put these files in your project folder:

```
train.csv
test.csv
sample_submission.csv
```

### **3️⃣ Run the script / notebook**

```bash
python mnist_classification.py
```

### **4️⃣ Output**

* Metric scores displayed
* Plots generated
* CNN submission file saved as:

```
submission_cnn.csv
```

---

## 📝 **Key Highlights**

✔ Multiple models implemented for comparison
✔ Fully reproducible code
✔ Clean visualizations of performance metrics
✔ CNN gives highest accuracy
✔ Perfect for ML/DL beginners and MNIST competitions

---

## 🤖 **Technologies Used**

* Python
* Pandas
* Scikit-Learn
* TensorFlow / Keras
* NumPy
* Matplotlib

---

## 📌 **Future Enhancements**

* Data augmentation for CNN
* Hyperparameter tuning (GridSearchCV, RandomSearch)
* Advanced CNN architectures (LeNet-5, ResNet, CNN-RNN hybrid)
