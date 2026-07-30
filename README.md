Customer Churn Prediction using Artificial Neural Networks (ANN)
Project Overview

This project predicts whether a bank customer is likely to leave (churn) using Machine Learning and Deep Learning techniques. It begins with traditional classification models and then develops multiple Artificial Neural Network (ANN) architectures to improve prediction performance.

The project also compares different network configurations such as hidden layers, neurons, activation functions, weight initializers, and optimizers to understand their impact on model accuracy.

Objectives
Predict customer churn using historical customer data.
Compare Machine Learning and Artificial Neural Networks.
Study the effect of different ANN architectures.
Evaluate various activation functions.
Compare different weight initialization techniques.
Compare optimization algorithms.
Identify the best-performing ANN model.
Dataset

Dataset Used

Churn_Modelling.csv

The dataset contains customer information such as:

Credit Score
Geography
Gender
Age
Tenure
Balance
Number of Products
Has Credit Card
Is Active Member
Estimated Salary

Target Variable:

Exited (0 = Customer stays, 1 = Customer leaves)
Technologies Used
Python
NumPy
Pandas
Matplotlib
Scikit-learn
TensorFlow
Keras
Project Workflow
1. Data Loading
Load customer churn dataset
Explore data
Separate features and target
2. Data Preprocessing
Label Encoding
Feature Scaling using StandardScaler
Train-Test Split
3. Machine Learning Models

The notebook first implements:

Decision Tree Classifier
Random Forest Classifier

These serve as baseline models.

4. Artificial Neural Network

Multiple ANN architectures are created using Keras Sequential API.

Experiments include:

One Hidden Layer
Two Hidden Layers
Five Hidden Layers
Hyperparameter Experiments
Hidden Layer Comparison

Different ANN architectures are tested with varying numbers of hidden layers.

Neuron Comparison

The project compares networks using:

4 neurons
8 neurons
16 neurons
32 neurons
64 neurons
Activation Function Comparison

Different activation functions are evaluated:

ReLU
Sigmoid
Tanh
Weight Initialization Comparison

The following initialization methods are compared:

Uniform
He Uniform
Glorot Uniform (Xavier)
Glorot Normal
Random Normal
Optimizer Comparison

Different optimizers are evaluated to determine their effect on convergence and prediction accuracy.

Examples include:

Adam
SGD
RMSProp
Adagrad

(Depending on the notebook execution.)

Model Evaluation

Performance is evaluated using:

Accuracy Score
Confusion Matrix
Classification Report
Training Accuracy
Validation Accuracy
Folder Structure
Customer-Churn-ANN/
│
├── ANN.ipynb
├── Churn_Modelling.csv
├── README.md
└── requirements.txt
Installation

Clone the repository

git clone https://github.com/yourusername/customer-churn-ann.git

Install dependencies

pip install -r requirements.txt

Run the notebook

jupyter notebook ANN.ipynb
Python Libraries
numpy
pandas
matplotlib
scikit-learn
tensorflow
keras
Key Learning Outcomes
Customer churn prediction
Data preprocessing techniques
Feature scaling
Classification using Machine Learning
Artificial Neural Networks
Hyperparameter tuning
Deep Learning model comparison
Performance evaluation
Future Improvements
Hyperparameter optimization using Grid Search or Keras Tuner
Cross-validation for better model evaluation
Feature selection techniques
Dropout layers to reduce overfitting
Batch Normalization
Early Stopping
Model deployment using Flask or Streamlit
Explainability using SHAP or LIME
Conclusion

This project demonstrates the application of Artificial Neural Networks for customer churn prediction. By experimenting with different ANN architectures, neuron counts, activation functions, weight initialization methods, and optimization algorithms, the project provides a comprehensive understanding of how neural network design influences predictive performance. The comparative analysis with traditional machine learning models highlights the strengths of deep learning for binary classification tasks and serves as a strong foundation for building production-ready customer retention systems.
