# Iris Flower Classification using K-Nearest Neighbors

## Project Overview

This project implements a K-Nearest Neighbors (KNN) classifier to predict the species of an Iris flower based on its physical measurements.

The Iris dataset contains measurements of three flower species:

- Setosa
- Versicolor
- Virginica

The objective is to build a classification model that learns from these measurements and predicts the correct flower species.

## Problem Statement

Given the sepal length, sepal width, petal length, and petal width of an Iris flower, predict whether it belongs to Setosa, Versicolor, or Virginica.

## Dataset

The project uses the Iris dataset available through Scikit-learn.

- Total observations: 150
- Number of features: 4
- Target classes: 3
- Features:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Import required libraries.
2. Load the Iris dataset.
3. Perform exploratory data analysis (EDA).
4. Understand feature distributions and relationships.
5. Split the dataset into training and testing sets.
6. Apply feature scaling using StandardScaler.
7. Train a KNN classification model.
8. Evaluate the model using:
   - Accuracy
   - Confusion Matrix
   - Classification Report
9. Perform hyperparameter tuning to find a suitable value of K.
10. Compare model performance with different configurations.
11. Visualize the decision boundary using selected features.

## Model

**Algorithm:** K-Nearest Neighbors Classifier

The model predicts the class of a new observation by identifying its K nearest training samples and selecting the majority class among them.

## Key Learnings

- Applied KNN to a multi-class classification problem.
- Understood why feature scaling is important for distance-based algorithms.
- Evaluated classification performance using multiple metrics.
- Explored the effect of different K values on model performance.
- Used hyperparameter tuning to improve model selection.
- Visualized classification decision boundaries.

## Conclusion

This project demonstrates how KNN can be applied to a real classification problem. It also reinforces the importance of preprocessing, feature scaling, model evaluation, and hyperparameter selection in building reliable machine learning models.
