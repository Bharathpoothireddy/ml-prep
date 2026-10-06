# Linear Regression — Algorithm Notebook

## Purpose
Deep understanding of Linear Regression — intuition, math, 
from-scratch implementation, sklearn, experiments, and interview prep.

## Contents
1. What is Linear Regression?
2. The cost function (why MSE?)
3. Gradient descent intuition
4. From-scratch NumPy implementation
5. Gradient descent visualization + learning rate
6. Train/test split + sklearn
7. Evaluation metrics (MAE, MSE, RMSE, R²)
8. Experiments (iterations, scaling)

## Key Takeaways
- MSE is smooth and penalizes large errors
- Gradient descent iteratively minimizes MSE
- Learning rate controls step size — too small = slow, too large = diverge
- Feature scaling speeds up convergence dramatically
- Sklearn uses the Normal Equation by default, not GD
- R² measures variance explained, not prediction accuracy in units
