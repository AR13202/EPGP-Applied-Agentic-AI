# Regularization

Regularization is a technique used in Machine Learning to reduce overfitting by adding an extra penalty term to the model's loss function.

- It discourages the model from becoming unnecessarily complex.
- It prevents the model from fitting noise in the training data.
- It improves generalization on unseen/test data.

Definition: Regularization is a technique in which additional information (a penalty term) is introduced into a model to reduce overfitting.

### Types of Regularization

There are three major types:
1. Ridge Regression (L2 Regularization)
2. Lasso Regression (L1 Regularization)
3. Elastic Net Regression (Combination of L1 and L2)

Regularization is commonly used with:
- Linear Regression
- Logistic Regression
- Perceptron and other ML models

### Understanding Overfitting

Overfitting occurs when a machine learning model performs exceptionally well on training data but poorly on testing or unseen data.

Characteristics:
- Very low training error.
- High testing error.
- Model learns noise and unnecessary patterns.
- Poor generalization to new datasets.


### Example: Linear Regression
The equation of a straight line is:
$$
y=mx+b
$$

Where:
- \(m\) = slope
- \(b\) = intercept

A model with an excessively large slope may fit the training observations too closely.

### Mathematics of Regularization

Linear Regression Loss Function
Ordinary Linear Regression minimizes Mean Squared Error (MSE):
\[
J(m,b)=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

Here, the objective is to minimize prediction error.

#### Adding Regularization

We add a penalty term to the original loss function:
\[
J(m,b)=MSE+\lambda m^2
\]

Where:
- \(MSE\) = Original prediction error.
- \(\lambda\) = Regularization parameter (hyperparameter).
- \(m^2\) = Penalty on the model coefficient.
The additional penalty discourages excessively large coefficients.

**Important:** In practical Ridge Regression, the penalty is applied to the model's feature coefficients, generally excluding the intercept.

Role of Lambda (\(\lambda\))

Lambda controls the strength of regularization.

(\(\lambda\)) = 0  	        No regularization; ordinary Linear Regression
Small \(\lambda\)           Weak regularization
Optimal \(\lambda\)	Better balance between fit and complexity
Very large \(\lambda\)	Strong penalty; possible underfitting

**Remember:** Increasing lambda generally reduces coefficient magnitudes and model complexity.


