**Regularization in Machine Learning**

**📌 Overview**

Regularization is a technique used in Machine Learning to prevent overfitting by adding a penalty term to the loss function. It helps the model generalize better to unseen data by discouraging overly complex models.

🎯 **Why Regularization?**

When a model learns the training data too well (including noise), it performs poorly on new data. This is called overfitting.


Regularization:

Reduces model complexity

Prevents overfitting

Improves generalization

Stabilizes model performance

**🧠Types of Regularization**

1️⃣ L1 Regularization (Lasso)

Adds penalty: λ Σ |w|

Can shrink some weights to exactly zero

Performs feature selection

Use Case: When we want a sparse model (less important features removed).

2️⃣ L2 Regularization (Ridge)

Adds penalty: λ Σ w²

Shrinks weights but does not make them zero

Produces smoother models

Use Case: When all features are important but need controlled influence.

3️⃣ Elastic Net

Combination of L1 and L2

Controlled by two parameters:

α (mixing ratio)

λ (regularization strength)

Use Case: When dataset has many correlated features.
