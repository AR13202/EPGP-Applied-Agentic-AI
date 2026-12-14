# Polynomial Regression

### Simple Linear Regression 

$$
Y = \beta_0 + \beta_1x
$$

### Multi-Linear Regression

$$
Y = \beta_0 + \beta_1x_1 + \beta_2x_2 + \dots + \beta_nx_n
$$

There can be some cases where both of our Regression equations might not fit and, that is because our data might not be linear. So, we a higher polynomial kind of equation in order to make a better equation.

Suppose, we have a non-linear data, on which these two equations are giving accurate response.

so to create Polynomial Regression Equation we need to experiment with different degrees and select the one that generalizes best to unseen data.

Common approaches include:
1. Train-test split.
2. Cross-validation.
3. Compare validation errors (MSE, RMSE).
4. Use regularization techniques such as Ridge or Lasso if necessary.

suppose we have data in this format (x | y).

so, here if we take the degree to be 2, in that our polynomial equation will be like  

$$
Y = \beta_0 + \beta_1x + \beta_2x^2
$$
so here, as we have taken the degree to be 2 so we took all the powers of x from 0 to 2 and created our equation.

`Although Polynomial Regression can fit nonlinear relationships, it is still considered a linear model because it is linear in its coefficients (β).`

For example:
\[
Y = \beta_0 + \beta_1x + \beta_2x^2
\]

Here, the relationship between X and Y is nonlinear, but the coefficients \(\beta_0,\beta_1,\beta_2\) are combined linearly.

If, we are having multiple factors in our data like $x_1$, $x_2$ and so on that are predicting our $Y$ value.

for that we can write our equation in two ways,

### 1. Without interaction terms

Here, we introduce polynomial powers of each independent variable separately.

Our features will be:
\[
1,\ x_1,\ x_2,\ x_1^2,\ x_2^2
\]

Our regression equation becomes:
\[
Y = \beta_0 + \beta_1x_1 + \beta_2x_2
+ \beta_3x_1^2 + \beta_4x_2^2
\]

What does this mean?
- \(x_1\): The effect of house area on price.
- \(x_1^2\): The nonlinear effect of house area on price.
- \(x_2\): The effect of bedrooms on price.
- \(x_2^2\): The nonlinear effect of bedrooms on price.

Here, we consider the individual effects of both variables, but we don't explicitly model their combined interaction.

### 2. With interaction terms

Now, we introduce one additional feature:
\[
x_1 \times x_2
\]

Our features become:
\[
1,\ x_1,\ x_2,\ x_1^2,\ x_1x_2,\ x_2^2
\]

Our equation becomes:
\[
Y = \beta_0 + \beta_1x_1 + \beta_2x_2 + \beta_3x_1^2 + \beta_4x_1x_2 + \beta_5x_2^2
\]

What does \(x_1x_2\) represent?

It captures how the effect of one variable on the target can depend on the value of another variable.

For example:

The impact of adding another bedroom might depend on the total area of the house.

A bedroom added to a 2,000 sq. ft. house might have a different impact on price compared with adding one to a 500 sq. ft. house.

The interaction term helps the model capture this combined effect.

`In this we do not have x1^2 * x2^2 as it will have degree of 4 not 2.`

---

Here as we have taken the degree to be 2 we can also take higher degree in order to make our equation to predict results with less error rate but, overdoing it can bring the issues of `overfitting` and doing it less can cause `underfitting`.

- Degree too low → Underfitting.
- Degree too high → Overfitting.

So, we need to find a suitable degree that fits best for our non-linear data.

Visual Representation of Non-Linear Data  
![alt text](image.png)

`Refer the code.ipynb to understand to see the code demo.`

---

# Bias Variance Trade-Off

Suppose we have following type of graphs.

![alt text](image-1.png)

Here,  Cross(X) -> training set   and,  Dot(.) -> Test Set

So, now to depict the best graph between these three we have two concepts for that 

1. **Bias**  - Error introduced when a model's predictions systematically differ from the actual underlying relationship in the data. (Difference in predicted value and training set value)
2. **Variance** - How much a model's predictions change when it is trained on different training datasets. (Difference in predicted value and test set value)

A simpler way to remember:
- Bias measures how far predictions are from the actual underlying pattern.
- Variance measures how sensitive the model is to changes in training data.

So, now if we depict our graphs where they have high/low Bias or Variance 

M1 - High Bias, Low Variance ( as the regression line is having high error rate so that is why it is having High Bias and Low Variance compared to M3 Graph)

M2 - Low Bias and Low Variance (as the average error rate is still less than M1 Graph and Low Variance compared to M1 and M3)

M3 - Low Bias and High Variance ( Low Bias as  the error rate between training set and predicted value is very less compared to m1 and m2 graphs and the error rate between test set and predicted values is too high that is why it is having High Variance)

**Model**      **Bias**	            **Variance**	**Interpretation**
M1	        High	    Low	        Underfitting
M2	        Low	            Low	        Good generalization
M3	        Low	            High    	Overfitting

Here, we can also say that our M1 graph represents `Underfitting` as in that our regression model is not properly trained on our given data set.

and, our M3 graph represents `OverFitting` as in that case our regression model is almost correctly following the training data set because of which it is having more error rate for test set values.

- M1: The model is too simple to capture the underlying pattern.
- M2: The model captures the underlying pattern reasonably well.
- M3: The model learns the training observations too closely, including noise.

So, from this graph we get to know that our `M2` represents the ideal model among the three, assuming it has low training and test errors and generalizes well.

so, we for creating a regression model we should focus on getting `Low Bias and Low Variance`.

Methods to achieve a good Bias-Variance Tradeoff

1. **Regularization** - Controls model complexity and helps reduce overfitting.
2. **Bagging** - Reduces variance by combining predictions from multiple models trained on different samples.
3. **Boasting** - Sequentially improves weak learners, often reducing bias, though it can also affect variance.


