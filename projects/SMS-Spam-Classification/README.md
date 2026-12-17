# SMS Spam Classification using Naive Bayes

## Project Overview

This project builds a machine learning model to classify SMS messages into two categories: Spam and Ham (Not Spam).

It uses the Multinomial Naive Bayes algorithm combined with text vectorization techniques to identify patterns in SMS messages and predict their categories.

## Problem Statement

Given an SMS message, predict whether it is a legitimate message or an unwanted spam message.

## Dataset

**SMS Spam Collection Dataset**

Source: UCI Machine Learning Repository

- Dataset contains labeled SMS messages.
- Target column: `label`
- Input column: `message`
- Classes:
  - Ham: Legitimate messages
  - Spam: Unwanted messages

Duplicate records are removed before model development.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Import required libraries.
2. Download and load the SMS Spam Collection dataset.
3. Inspect and clean the dataset.
4. Perform exploratory data analysis.
5. Analyze class distribution and message lengths.
6. Split the data into training and testing sets.
7. Convert text into numerical features using CountVectorizer and TF-IDF.
8. Build a Multinomial Naive Bayes classification pipeline.
9. Establish a majority-class baseline.
10. Perform stratified cross-validation.
11. Tune vectorization and Naive Bayes hyperparameters using GridSearchCV.
12. Evaluate the selected model on unseen test data.
13. Analyze predictions using a confusion matrix and classification report.
14. Examine false positives and false negatives.
15. Test the model with custom SMS messages.

## Algorithm

**Multinomial Naive Bayes**

Multinomial Naive Bayes is suitable for classification tasks involving discrete word counts and non-negative text features.

It estimates the probability of each class using prior probabilities and feature likelihoods.

## Feature Extraction

Two text vectorization techniques are explored:

- **CountVectorizer:** Represents messages using word occurrence counts.
- **TfidfVectorizer:** Represents messages using term frequency and inverse document frequency.

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Spam F1-score is used as the hyperparameter tuning metric.

## Key Learnings

- Applied Naive Bayes to a real-world text classification problem.
- Understood the importance of text vectorization.
- Compared CountVectorizer and TF-IDF.
- Implemented a Pipeline to prevent data leakage.
- Applied cross-validation and hyperparameter tuning.
- Evaluated classification performance using multiple metrics.
- Analyzed incorrect predictions and tested custom messages.

## Conclusion

This project demonstrates the application of Multinomial Naive Bayes to SMS spam detection.

It combines text feature extraction, probabilistic classification, cross-validation, and model evaluation to build a practical text classification system.
