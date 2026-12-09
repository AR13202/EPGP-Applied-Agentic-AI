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

But the algorithm does not need to know where the minimum is beforehand.

It only needs information about the slope at its current position.

But this brings us to an important question:

so for this we can use differentiation as from differentiation we can get the slope of the equation at any point.

so, for example if we have b = -10, this places us somewhere on the left side of the curve. our objective is to move towards the minimum.

At this point we have two possible direction
1. Increase b: Move towards right
2. Decrease b: Move towards left

so from derivative we get
1. Negative slope: we move towards right (Increase b)
2. Positive slope: we move towaeds left (decrease b)

In short, to find the minimum we find the new b by subtracting the slope from previous b value

so, 
$$
\boxed{
b_{\text{new}}=b_{\text{old}}-
\frac{dL}{db}
}
$$
This is the fundamental update mechanism of Gradient Descent.

so we if try it with an example we see that we are following a zig-zag pattern and eventually getting to that required point we need.

However, there is still one problem.

What if the derivative is very large?

We might take an excessively large step and jump over the minimum.

To solve this, we introduce another concept.

---

### Learning Rate

Imagine that you are walking down a mountain.

You know the downhill direction, but how big should your next step be?
- Should you take a step of 10 metres?
- Should you take a step of 1 metre?
- Should you take a step of 10 centimetres?
Taking excessively large steps might make you cross the valley and end up on the other side.

Taking extremely small steps might make your journey unnecessarily slow.

Gradient Descent faces exactly the same problem.

To control the size of each step, we introduce a parameter called the Learning Rate (\(\alpha\)).

Our updated equation becomes:
$$
\boxed{
b_{\text{new}}=
b_{\text{old}}-
\alpha\frac{dL}{db}
}
$$
The learning rate controls how much of the derivative we use to update the parameter.

### Understanding with an example

Suppose:
\[
b_{\text{old}}=-10
\]

And the derivative at this position is:
\[
\frac{dL}{db}=-5
\]

Let's assume our learning rate is:
\[
\alpha=0.1
\]

Substituting into the equation:
\[
b_{\text{new}}=-10-(0.1\times-5)
\]

\[
b_{\text{new}}=-10+0.5
\]

\[
\boxed{b_{\text{new}}=-9.5}
\]

We have moved from -10 to -9.5, towards the minimum.

This is one iteration of Gradient Descent.

We will repeat the same process using the new value of \(b\).

**What happens when the Learning Rate changes?**

**Learning Rate too high:** If the learning rate is very large, we may jump over the minimum repeatedly. This can cause oscillations or even divergence instead of convergence.

**Learning Rate too low:** If the learning rate is extremely small, we will move towards the minimum very slowly. It may take many iterations to reach a sufficiently good solution

The important takeaway is that we need an appropriate learning rate to achieve efficient convergence.

### When to stop?

so, we know the equation now but when do we really need to stop?

For, this we have 2 approaches.

**Approach 1: Check the change in parameter value**

Compare the old and new parameter values:
\[
\boxed{
|b_{\text{new}}-b_{\text{old}}|<\epsilon
}
\]

Here, \(\epsilon\) is a very small threshold.

For example:
\[
|b_{\text{new}}-b_{\text{old}}|<0.001
\]

If the difference becomes sufficiently small, it means that our updates are no longer making significant changes.

**Approach 2: Set a maximum number of iterations**

Another approach is to decide beforehand how many times the update operation should run.

For example:
- 100 iterations
- 500 iterations
- 1,000 iterations

Once the algorithm completes the specified number of iterations, it stops. Here, we also mention iterations as epochs.

---

### Mathematical Formulation

we understood Gradient Descent intuitively using the mountain analogy. Now, let's convert that intuition into mathematical equations.

1. The problem: Finding the best-fit line
Suppose we have a dataset and want to apply Linear Regression.

Our objective is to find the best-fit straight line:
\[
\hat y=mx+b
\]

Where:
- \(m\) = slope of the line
- \(b\) = intercept of the line
- \(x\) = input feature
- \(\hat y\) = predicted output
We need to find the correct values of \(m\) and \(b\).

For simplicity, the lecture fixes the slope at:
\[
m=78.35
\]

So, instead of optimizing two parameters, we only need to optimize \(b\).

Our objective is to find the optimal intercept \(b\).
2. Step 1 – Initialize the parameter
Gradient Descent needs a starting point.

We randomly initialize the intercept:
\[
b=b_0
\]

For example:
\[
b_0=0
\]

This is just our initial guess. It does not have to be the correct value.

Think of it like starting at some random position on a mountain. We will gradually move towards the bottom.
3. Step 2 – Define the loss function
How do we know whether our current intercept is correct?

We calculate the prediction error using a loss function.

For Linear Regression, the lecture uses the Sum of Squared Errors:
\[
L(b)=\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

Since:
\[
\hat y_i=mx_i+b
\]

We can substitute it into the loss function:
\[
\boxed{L(b)=\sum_{i=1}^{n}(y_i-mx_i-b)^2}
\]

Where:
- \(n\) = total number of data points
- \(y_i\) = actual output
- \(mx_i+b\) = predicted output
- \(y_i-mx_i-b\) = prediction error
Intuition: The loss function tells us how far our current regression line is from the actual data points. Our goal is to minimize this loss.
4. Step 3 – Calculate the slope (derivative)
Now comes the most important mathematical step.

We know our current intercept \(b\), and we can calculate its loss.

But we still need to answer:

Should we increase or decrease the value of \(b\)?

To answer this, we calculate the derivative of the loss function with respect to \(b\).
\[
\frac{dL}{db}
=
\frac{d}{db}
\left[
\sum_{i=1}^{n}(y_i-mx_i-b)^2
\right]
\]

We take the summation outside the differentiation:
\[
\frac{dL}{db}
=
\sum_{i=1}^{n}
\frac{d}{db}(y_i-mx_i-b)^2
\]

Using the chain rule:
\[
\frac{d}{db}(u^2)=2u\frac{du}{db}
\]

Here:
\[
u=y_i-mx_i-b
\]

And:
\[
\frac{du}{db}=-1
\]

Therefore:
\[
\frac{dL}{db}
=
\sum_{i=1}^{n}
2(y_i-mx_i-b)(-1)
\]

Finally:
\[
\boxed{
\frac{dL}{db}
=
-2\sum_{i=1}^{n}(y_i-mx_i-b)
}
\]

If we put `b=0` we get

\[
\boxed{\frac{dL}{db}=-2\sum_{i=1}^{n}(y_i-mx_i)}
\]

This gives us the slope of the loss function at \(b=0\).


Important formula
This derivative tells us the direction in which the loss function is increasing or decreasing at our current value of \(b\).
- Negative derivative → increase \(b\).
- Positive derivative → decrease \(b\).
- Zero derivative → stationary point (for this convex loss function, its minimum).
5. Step 4 – Calculate the step size
Now that we have the derivative, we know which direction to move.

But how much should we move?

For that, we use the Learning Rate (\(\alpha\)).
\[
\text{Step Size}=\alpha\times\frac{dL}{db}
\]

Where:
- \(\alpha\) = learning rate
- \(\frac{dL}{db}\) = derivative or slope
The learning rate controls how big each update should be.

For example, if:
\[
\alpha=0.1
\]

And:
\[
\frac{dL}{db}=-20
\]

Then:
\[
\text{Step Size}=0.1\times(-20)=-2
\]

The negative sign indicates the direction of the update.
6. Step 5 – Update the intercept
This is the actual Gradient Descent update rule:
\[
\boxed{
b_{\text{new}}=b_{\text{old}}-
\alpha\frac{dL}{db}
}
\]

In simple words:

New value = Old value − Step Size

Let's use the previous example:
\[
b_{\text{old}}=0
\]

\[
\alpha=0.1
\]

\[
\frac{dL}{db}=-20
\]

Substitute:
\[
b_{\text{new}}=0-(0.1\times-20)
\]

\[
\boxed{b_{\text{new}}=2}
\]

Our intercept has moved from 0 to 2.

Now we repeat the same process using the new value of \(b\).


---


### Effect of Learning Rate


![alt text](image-1.png)

image 1 - learning rate is small
image 2 - learning rate is appropriate
image 3 - learning rate is too high

Learning Rate depends on our data we need to fine tune it according to our data. Too high and too low learning rate can bring incorrect result.

**Gradient Descent is an optimzation technique it can be used in various concepts of machine learning from Linear Regression to Logistic Regression given our loss function is differentiable**

### Calculating M in Gradient Descent


for this we need to differentiate our loss function with respect to m

so,

$$
\frac{dl}{db} = -2\sum{(y_i-mx_i-b)} x_i
$$

