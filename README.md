# K-Nearest Neighbors (KNN) Classifier on Iris Dataset

## Overview
This is a machine learning project where I built a model to classify Iris flowers into three species: Setosa, Versicolor, and Virginica. I used the K-Nearest Neighbors (KNN) algorithm and followed a complete ML workflow including data preprocessing, training, evaluation, and visualization.

## Dataset
I used the built-in Iris dataset from scikit-learn. It contains 150 samples of Iris flowers, each with 4 features:
- Sepal length
- Sepal width
- Petal length
- Petal width  

The target label represents the species of the flower.

## How It Works
1. Load and explore the dataset.
2. Split data into training (80%) and testing (20%) sets.
3. Scale the features for better distance calculations.
4. Train a KNN classifier (K=5).
5. Evaluate the model using:
   - Accuracy
   - Confusion Matrix
   - Classification Report
6. Test multiple K values (1–14) to find the best K.

## Results
- The model achieved high accuracy (~95–100%).
- The confusion matrix shows that almost all samples were classified correctly.
- The accuracy vs K graph helps find the optimal value of K.

## Tools and Libraries
- Python
- Pandas, NumPy (for data handling)
- Matplotlib, Seaborn (for visualizations)
- scikit-learn (for dataset, preprocessing, KNN, and evaluation metrics)

## Key Learnings
- Understanding how KNN works and the importance of distance-based classification.
- The role of scaling features in ML models.
- How to evaluate a model using accuracy, confusion matrix, and classification report.
- How to tune hyperparameters, especially choosing the best K.
- Structuring a machine learning project from start to finish.

## Conclusion
This project helped me understand how to classify data using similarity-based methods. It also gave me practical experience with building, evaluating, and visualizing a machine learning model in Python.
