# 🌸 Iris Flower Classification Using Decision Tree

## 📌 Project Overview

This project implements a **Decision Tree Classification** algorithm
using Python and Scikit-Learn to predict the species of Iris flowers
based on their physical measurements.

The model classifies flowers into three categories: - Setosa -
Versicolor - Virginica

The project demonstrates the complete machine learning workflow,
including data loading, model training, prediction, and performance
evaluation.

## 🎯 Project Objectives

-   Understand supervised machine learning classification.
-   Implement a Decision Tree Classifier.
-   Train and test the model using the Iris dataset.
-   Evaluate performance using accuracy and a confusion matrix.
-   Visualize the decision tree.
-   Analyze model performance using precision, recall, and F1-score.

## 🛠️ Technologies Used

-   Python
-   NumPy
-   Pandas
-   Scikit-Learn
-   Matplotlib
-   Seaborn

## 📊 Dataset Information

The project uses the built-in Iris dataset from Scikit-Learn.

  Parameter          Description
  ------------------ -------------
  Total Samples      150
  Input Features     4
  Output Classes     3
  Training Samples   120
  Testing Samples    30
  Train-Test Split   80:20

### Input Features

1.  Sepal Length (cm)
2.  Sepal Width (cm)
3.  Petal Length (cm)
4.  Petal Width (cm)

### Target Classes

-   Setosa (0)
-   Versicolor (1)
-   Virginica (2)

## ⚙️ Machine Learning Workflow

1.  Import the required Python libraries.
2.  Load the Iris dataset.
3.  Separate input features (`X`) and target labels (`y`).
4.  Split the dataset into training and testing sets.
5.  Initialize the Decision Tree Classifier using the Gini impurity
    criterion.
6.  Train the model using the training dataset.
7.  Predict flower species using the testing dataset.
8.  Evaluate the model using accuracy, confusion matrix, and
    classification report.
9.  Visualize the trained decision tree and confusion matrix.

## 🌳 Machine Learning Algorithm

**Decision Tree Classifier**

A Decision Tree is a supervised machine learning algorithm that uses
feature-based decision rules to classify input data.

Model configuration:

  Parameter       Value
  --------------- --------------------------
  Algorithm       Decision Tree Classifier
  Criterion       Gini Impurity
  Maximum Depth   3
  Random State    42

## 📈 Model Performance

The model achieved the following results on the selected test dataset:

  Evaluation Metric         Result
  ----------------------- --------
  Accuracy                    100%
  Precision (Macro Avg)       1.00
  Recall (Macro Avg)          1.00
  F1-Score (Macro Avg)        1.00
  Total Test Samples            30
  Correct Predictions           30
  Incorrect Predictions          0

### Confusion Matrix

``` text
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]
```

All 30 test samples were correctly classified in this particular
train-test split. This result does not guarantee the same performance on
other splits or unseen real-world data.

## 📷 Project Visualizations

### 1. Confusion Matrix Heatmap

![Confusion Matrix](confusion_matrix.png)

### 2. Decision Tree Visualization

![Decision Tree](decision_tree.png)

## 🚀 How to Run This Project

### Step 1: Clone the Repository

Replace `YOUR-USERNAME` with your GitHub username.

``` bash
git clone https://github.com/YOUR-USERNAME/Iris-Flower-Classification.git
```

### Step 2: Navigate to the Project Directory

``` bash
cd Iris-Flower-Classification
```

### Step 3: Install Required Libraries

``` bash
pip install -r requirements.txt
```

### Step 4: Run the Python Script

``` bash
python iris_classification.py
```

The program displays the model evaluation results and generates the
visualization images.

## 📁 Project Structure

``` text
Iris-Flower-Classification/
│
├── iris_classification.py
├── README.md
├── requirements.txt
│
├── confusion_matrix.png
└── decision_tree.png
```

## 📚 Key Learnings

Through this project, I learned:

-   Fundamentals of supervised machine learning.
-   Decision Tree classification.
-   Training and testing dataset splitting.
-   Gini impurity and feature-based splitting.
-   Model evaluation techniques.
-   Confusion matrix interpretation.
-   Precision, recall, and F1-score.
-   Machine learning model visualization using Python.

## 🔮 Future Improvements

-   Implement Random Forest Classification.
-   Perform K-Fold Cross-Validation.
-   Apply hyperparameter tuning.
-   Compare Decision Tree with other classification algorithms.
-   Evaluate performance on different train-test splits.

## 👨‍💻 Author

**Yogesh Mahawar**

M.Tech \| Signal Processing and Communication Engineering\
IIT Bhubaneswar

------------------------------------------------------------------------

⭐ If you find this project useful, consider giving this repository a
star!
