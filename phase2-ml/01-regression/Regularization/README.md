# Regularization — Ridge & Lasso

## Purpose
Understand how L1 and L2 penalties prevent overfitting in 
linear models and perform feature selection.

## Contents
1. Overfitting in linear regression
2. Ridge (L2) — math, from-scratch, sklearn
3. Lasso (L1) — math, from-scratch, sklearn
4. ElasticNet — combining L1 and L2
5. Coefficient paths visualization
6. Feature selection demo

## Key Takeaways
- Ridge shrinks coefficients but never zeros them
- Lasso zeros coefficients → automatic feature selection
- L1 has a sharp corner at 0 → sparsity
- L2 has a smooth minimum → shrinkage
- ElasticNet = compromise
- Always standardize features before regularizing
