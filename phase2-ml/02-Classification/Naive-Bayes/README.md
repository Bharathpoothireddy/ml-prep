# Naive Bayes

## Overview

Naive Bayes is a supervised machine learning algorithm based on Bayes' Theorem. It is primarily used for classification problems and predicts classes by calculating posterior probabilities using prior probabilities and feature likelihoods.

The objective of this section is to understand the mathematical foundation of Naive Bayes and implement Gaussian Naive Bayes from scratch using NumPy.

## Learning Objectives

- Understand conditional probability and Bayes' Theorem.
- Understand prior, likelihood, evidence, and posterior probabilities.
- Learn the conditional independence assumption.
- Derive the Naive Bayes classification rule.
- Understand Gaussian, Multinomial, and Bernoulli Naive Bayes.
- Understand Laplace smoothing.
- Learn why logarithmic probabilities are used.
- Implement Gaussian Naive Bayes from scratch using NumPy.
- Compare the scratch implementation with Scikit-learn.

## Topics Covered

1. Introduction and intuition
2. Conditional probability
3. Bayes' Theorem
4. Prior, likelihood, evidence, and posterior
5. Conditional independence assumption
6. Mathematical derivation of Naive Bayes
7. Types of Naive Bayes
8. Gaussian distribution
9. Laplace smoothing
10. Log probabilities and numerical stability
11. Scratch implementation using NumPy
12. Scikit-learn implementation

## Implementation

Gaussian Naive Bayes is implemented from scratch using NumPy.

The implementation calculates class priors, feature means, and variances during training and uses Gaussian likelihoods to predict the most probable class.

The implementation is evaluated using the Iris dataset and compared with Scikit-learn's GaussianNB.

## Key Takeaway

Naive Bayes is a probabilistic classification algorithm that combines prior probabilities and feature likelihoods using Bayes' Theorem.

Its conditional independence assumption simplifies probability calculations, making it computationally efficient and particularly useful for classification tasks such as spam detection and document categorization.
