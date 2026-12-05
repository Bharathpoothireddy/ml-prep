# K-Nearest Neighbors (KNN)

## Purpose
Deep understanding of KNN — intuition, distance math, from-scratch implementation,
sklearn, hyperparameter tuning, and interview prep.

## Contents
- What is KNN? (lazy learner, instance-based, non-parametric)
- Distance metrics (Euclidean, Manhattan, Minkowski, Hamming)
- Feature scaling & data leakage
- Choosing K (bias-variance trade-off, √N heuristic, cross-validation)
- Distance-weighted KNN (w = 1/d)
- KNN for regression (average of neighbors)
- Curse of dimensionality
- Advantages & limitations
- From-scratch NumPy implementation
- Complexity analysis (train O(1), predict O(MND + MN log N))

## Key Takeaways
- KNN is a lazy, non-parametric, instance-based learner — stores data, computes at predict time
- Distance metric choice matters — Euclidean is default, Manhattan is robust to outliers
- Feature scaling is mandatory — large-range features dominate distance otherwise
- Small K → overfitting (noisy boundaries); large K → underfitting (too smooth)
- Start with K ≈ √N, then tune via cross-validation
- Distance weighting (w = 1/d) gives closer neighbors more influence
- Prediction is expensive — O(MND) per test set, grows with training data size
- Curse of dimensionality — distances lose meaning as features increase
- KNN handles both classification (majority vote) and regression (mean of neighbors)
