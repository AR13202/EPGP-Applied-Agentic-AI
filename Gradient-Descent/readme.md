# Gradient Descent

- Gradient Descent is the first order iterative optimization algorithm for finding a local minimum of a differentiable function.
- It is an Optimization Algorithm i.e. obtaining best performance

---

Before Understanding Gradient Descent, let's revist what we were doing in linear regression. 

suppose we have a dataset containing student's CGPA and there corresponding placement packages. Our objective is to find a straight line that best represents the relationship between these two variables.

We know the equation of a straght line:
$$
\hat{y} = mx + b
$$
But, we don't initially know the correct values of m and b. we need to find the values that produce the best-fitting line. So, for this we can use the Loss Function.
aths
$$
L = \sum_{i=1}^n(y_i - (mx_i + b))^2
$$

Our Objective is simple, we need to find the values of m and b for which the Loss Function becomes minimum.

`This is the Optimization problem that gradient Descent tries to solve.`

---

### Why do we need Gradient Descent ?

In Linear Regression, we have a technique called Ordinary Least Squares (OLS), which can directly calculate the optimal values of the parameters.

However, as the number of features and dimensions increases, calculating the solution using matrix operations can become computationally expensive.

We therefore need another approach that can find the minimum of the loss function without directly solving the entire equation.

This is where Gradient Descent comes in.

Think of it this way:

Instead of directly calculating where the minimum is, we start somewhere and gradually move towards it.

That is the central idea behind Gradient Descent.

---


To, simplify the current example, lets assume that we already know the correct slope:
$$
m = 78.35
$$
Now, we only need to find the correct intercept b.

Our prediction equation becomes: 
$$

\hat{y} = 78.35x + b
$$
And our loss function becomes:
$$
L(b) = \sum_{i=1}^n(y_i - (78.35x_i + b))^2
$$
So, now the loss function depends on just one variable: $b$. This makes it easier to visualize how Gradient Descent works.

So, now if we try to plot a graph between $L$ and $b$. we get something like this 

![alt text](image.png)

Now, there is a point at the bottom of the curve where the loss is minimum. That is exactly the point we want to reach.

---

