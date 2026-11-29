# Multi Linear Regression

Till now, we have learned `Linear Regression`, in which there is only one input and one output column but, if we look into the real world scenario there is not always one element that is affecting the result. Like, if we took one example of that `Experience` and `Salary` and say that salary only depends on experience that will not be true for real world example. there can be other factors as well that can affect the salary of a person like person age, city, qualifications and many more that can also play major role in finding/predicting a person's salary. So for this purpose we can use `Multi Linear Regression`.

---

### Equation for Multi Linear Regression

So, lets take an data of students placement salary. we have few columns in it.

Percentage, IQ, Salary

Here we salary is dependent on students percentage and iq both so we have to two inputs in this case and one output. 

so, similar to the Linear Regression our equation will be,

```math
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2
```
here, $x_1$ is the student's percentage, and
        $x2$ is the student's IQ

In Multi Linear Regression, we deal in more than 2 axis. like, according to the current data as the two input and one output column so here it is a 3d plane but, as the input increases the number of axis also increases.

So, this means that our equation for multi linear regression keeps on increasing. So we need a `Generic Multi Linear Regression's equation`.

```math
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3 + ....... + \beta_n x_n
```
`In Multi Linear Regression`, our main goal is to find the values of  $\beta_0$ , $\beta_1$, $\beta_2$, ..... , $\beta_n$

we can also understand $\beta_0$ as the intercept and $beta_1$ slope of $x_1$

This Generic Equation is a hyperplane in an N-dimensional cordinate system.

`The regression coefficient indicates how much the predicted output changes with a one-unit increase in the corresponding feature, keeping other features constant. Its magnitude should be interpreted in the context of the feature's scale`

---

### Deriving the Mathematical Equation for MLR

Lets take an example of a university placement records

lets suppose the data is like this

| Student | CGPA ($X_1$) | IQ ($X_2$) | Placement Package ($Y$) |
| ------- | ---------------- | -------------- | --------------------------- |
| 1       | 8                | 80             | 8                           |
| 2       | 7                | 70             | 7                           |
| 3       | 5                | 120            | 15                          |


Here, we can see that the student placement is depended on CGPA and IQ.

Lets, take the Actual placement package of the student as Y

and, the predicted placement package by our regression model as  $\hat{Y}$

so our predicted value for first student can be like this,

```math
\hat{Y_1} = \beta_0 + \beta_1 8 + \beta_2 80
```

Here, $\beta$ is the same as we have discussed above. So, this the predicted percentage of one student, similarly we can predict values of all the students as well. and currently as there are only two deciding factors. lets, say if there are like m independed features so our equation will look something like this.

```math
\hat{Y_1} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3 + ....... + \beta_n x_n
```

now if we have like n students and we want to showcase the predicted values of those N students. we can do it with the help of matrics like this

```math
\hat{Y} =
\begin{bmatrix}
\hat{Y_1} \\
\hat{Y_2} \\
\hat{Y_3} \\
\vdots \\
\hat{Y_n}
\end{bmatrix}
```

So, here we have putted each and every predicted value in a matrix and $\hat{Y}$ denotes this matrix

here our actual output vector will be like this

```math
Y =
\begin{bmatrix}
Y_1 \\
Y_2 \\
Y_3 \\
\vdots \\
Y_n
\end{bmatrix}
```

so, now we can write equation of this matrix as.
```math
\begin{bmatrix}
\hat{Y}_1\\
\hat{Y}_2\\
\hat{Y}_3\\
\vdots\\
\hat{Y}_n
\end{bmatrix}
=
\begin{bmatrix}
\beta_0+\beta_1X_{11}+\beta_2X_{12}+\cdots+\beta_mX_{1m}\\
\beta_0+\beta_1X_{21}+\beta_2X_{22}+\cdots+\beta_mX_{2m}\\
\beta_0+\beta_1X_{31}+\beta_2X_{32}+\cdots+\beta_mX_{3m}\\
\vdots\\
\beta_0+\beta_1X_{n1}+\beta_2X_{n2}+\cdots+\beta_mX_{nm}
\end{bmatrix}
```

Now, we can break this right hand side as into dot product of two matrices.

```math
\begin{bmatrix}
\hat{Y}_1 \\
\hat{Y}_2 \\
\hat{Y}_3 \\
\vdots \\
\hat{Y}_n
\end{bmatrix}
=
\begin{bmatrix}
1 & X_{11} & X_{12} & X_{13} & \cdots & X_{1m} \\
1 & X_{21} & X_{22} & X_{23} & \cdots & X_{2m} \\
1 & X_{31} & X_{32} & X_{33} & \cdots & X_{3m} \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots \\
1 & X_{n1} & X_{n2} & X_{n3} & \cdots & X_{nm}
\end{bmatrix}
\begin{bmatrix}
\beta_0 \\
\beta_1 \\
\beta_2 \\
\beta_3 \\
\vdots \\
\beta_m
\end{bmatrix}
```


So, now to simplify the equation we can use notation to simply write the right hand side matrix as $X\beta$. So, our equation will be like 

```math
\boxed{\hat{Y}=X\beta}
```
`So, this is the equation of Multi Linear Regression`

Lets look at the shape of each matrix,


$\hat{Y}$ = $N$ x $1$,

$X$ = $N$ x ($M$+$1$),

$\beta$ = ($M$+$1$) x $1$


Now, similar to Linear Regression we also have Error Function in Multi Linear Regression

---

### Error Functions

Similar to Linear Regression we have `Sum of Squared Error` in MLR as well.

In Linear Regression we have a line to represent the regression model and in multi linear Regression we have plane to represent.

![alt text](image.png)

So, our equation of `Sum of Squared Error` will be similar to that of LR

i.e.

```math
E = \sum_{i=1}^n{(Y_i - \hat{Y_i})^2}
```

---
### Deriving the Error Function

So our derived output is $\hat{Y}$ and our acutual output is Y

like this we can write the `Residual Error` as 

```math
\boxed{e = Y - \hat{Y}}
```

so we can write it in matrix format as 

```math
\boxed{
e 
=
\begin{bmatrix}
Y_1 - \hat{Y_1} \\ 
Y_2 - \hat{Y_2} \\ 
\vdots \\
Y_n - \hat{Y_n}
\end{bmatrix}}
```

so, now lets multiply both size with the transpose of the matrix

```math
\boxed{
e^Te
= 
\begin{bmatrix}
Y_1 - \hat{Y_1} && Y_2 - \hat{Y_2} && \dots && Y_n - \hat{Y_n}
\end{bmatrix}
\begin{bmatrix}
Y_1 - \hat{Y_1} \\ 
Y_2 - \hat{Y_2} \\ 
\vdots \\
Y_n - \hat{Y_n}
\end{bmatrix}}
```

Now, if we multipy the RHS we get

```math
e^Te = (Y_1 - \hat{Y_1})^2 + (Y_2 - \hat{Y_2})^2 + \dots + (Y_n - \hat{Y_n})^2  
```

```math
\boxed{e^Te = \sum_{i=1}^n{(Y_i - \hat{Y_i})^2}}
```

So, this is how our equation for Error function is derived and thus we can say that 

```math
\boxed{E = e^Te}
```

So, The main objective of the Error Function is to minimise the prediction error of our regression model. To achieve this, we need to find the optimal values of the regression coefficients $(\beta_0, \beta_1, \beta_2, \ldots, \beta_M)$ that produce the minimum difference between the actual and predicted values. Since simply adding residuals can cause positive and negative errors to cancel each other out, we use the Sum of Squared Errors (SSE) as our error function. Therefore, our goal is to find the values of $\beta$ that minimise the sum of squared residuals, resulting in the best-fitting regression model under the least-squares criterion.

Now, in order to find $\beta$ we can write our equation as

```math
E = (Y - \hat{Y})^T(Y-\hat{Y})
```

here, we have used the residual error in place of $e$. Moving forard with equation.

```math
E = (Y^T - \hat{Y}^T)(Y - \hat{Y}) 
\\[8pt]
E = Y^TY - Y^T\hat{Y} - \hat{Y}^TY + \hat{Y}^T\hat{Y}
```

**These two expressions $Y^T\hat{Y}, \hat{Y}^TY$ are same.**

The two expressions are mathematically equivalent because the dot product of two vectors is commutative. Therefore, changing the order of the vectors does not change the result.

```math
 \boxed{Y^T\hat{Y}=\hat{Y}^TY} 
```

This is because both expressions produce a scalar value by multiplying corresponding elements of the two vectors and adding them together.

Therefore:

```math
\boxed{-Y^T\hat{Y}-\hat{Y}^TY=-2Y^T\hat{Y}}
```

So, our equation will be,

```math
E = Y^TY - 2Y^T\hat{Y} + \hat{Y}^T\hat{Y} 
\\[10pt]
E= Y^TY - 2Y^TX\beta + (X\beta)^T(X\beta) 
\\[10pt]
E= Y^TY - 2Y^TX\beta + \beta^TX^TX\beta
```

here, we get $X\beta$ from the above derived equation i.e. $\hat{Y}=X\beta$ 

so, now to achieve the value of $\beta$ that minimises this function, we can use differentiation for this.

**Why differentiation?** if we plot the graph between $E$ and $\beta$ we get something like this

![alt text](image-1.png)

so, from the graph we get to know that at the `minima` we have to lowest $E$ value. so that is why we need to use differentiation

**Differentiating the Error Function**

```math
\boxed{\frac{dE}{d\beta}=0} 
```

**Substituting the Error Function**

```math
-2Y^TX+2\beta^TX^TX=0
```

**Rearranging the Equation**

```math
2\beta^TX^TX=2Y^TX
```

**Dividing both sides by 2:**

```math
\boxed{\beta^TX^TX=Y^TX}
```
.
**Multiplying by the inverse matrix**

```math
\beta^T X^T X (X^T X)^{-1}
=
Y^T X (X^T X)^{-1}
```

**Differentiation of the quadratic term**

```math
\frac{d}{d\beta}(\beta^T X^T X\beta)
=
2\beta^T X^T X
```


This uses the matrix differentiation rule for a symmetric matrix $(A)$:

```math
\frac{d}{d\beta}(\beta^T A\beta)=2\beta^T A 
```

**Symmetric matrix property**

```math
(X^T X)^T=X^T X
```

Since:

```math
 A^T=A 
```

The matrix $(X^TX)$ is symmetric.

Its inverse is also symmetric:

```math
 \left[(X^TX)^{-1}\right]^T=(X^TX)^{-1} 
```

**Taking the transpose**

```math
\beta =
\left[(X^T X)^{-1}\right]^T
(X^T Y)
```

**Final Ordinary Least Squares (OLS) Equation**

Using the symmetric matrix property:

```math
\boxed{ \beta=(X^TX)^{-1}X^TY }
```

Final OLS Solution

This equation gives us the optimal regression coefficients that minimise the sum of squared residuals.

**Important:** This is known as the **Normal Equation** in Multiple Linear Regression.

### **Additional Mathematical Concepts in MLR – OLS Derivation**

**1. Understanding the Dimensions of the OLS Equation**

We have already derived the Ordinary Least Squares (OLS) equation:

```math
 \boxed{\beta=(X^TX)^{-1}X^TY} 
```

Before proceeding, let's understand the dimensions of each matrix to ensure that the multiplication is mathematically valid.

Let's assume:

- $(N)$ = Number of observations (students).
- $(M)$ = Number of independent features.

The dimensions of the matrices are:

| Matrix            | Dimensions             |
| ----------------- | ---------------------- |
| $(X)$           | $(N\times(M+1))$     |
| $(X^T)$         | $((M+1)\times N)$    |
| $(X^TX)$        | $((M+1)\times(M+1))$ |
| $((X^TX)^{-1})$ | $((M+1)\times(M+1))$ |
| $(Y)$           | $(N\times1)$         |
| $(X^TY)$        | $((M+1)\times1)$     |
| $(\beta)$       | $((M+1)\times1)$     |

### **Verifying Matrix Multiplication**

Substituting the dimensions into the OLS equation:

```math
 \underbrace{(M+1)\times(M+1)}\_{(X^TX)^{-1}} \times \underbrace{(M+1)\times N}\_{X^T} \times \underbrace{N\times1}\_{Y} 
```

The resulting dimensions are:

```math
 \boxed{\beta=(M+1)\times1} 
```

Therefore, the coefficient vector contains $(M+1)$ values, including the intercept $(\beta_0)$.

### **2. Understanding Symmetric Matrices**

Before deriving the final OLS equation, we need to understand an important property of symmetric matrices.

A matrix is called a **Symmetric Matrix** when its transpose is equal to the original matrix.

Mathematically:

```math
 \boxed{A^T=A} 
```

In our OLS derivation, we encounter the matrix $(X^TX)$.

Let's check whether this matrix is symmetric:

```math
 (X^TX)^T 
```

Using the transpose property:

```math
 (AB)^T=B^TA^T 
```

We get:

```math
 (X^TX)^T=X^T(X^T)^T 
```

Since:

```math
 (X^T)^T=X 
```

Therefore:

```math
 \boxed{(X^TX)^T=X^TX} 
```

Hence, $(X^TX)$ is a symmetric matrix.

### **3. Inverse of a Symmetric Matrix Is Also Symmetric**

An important property of matrices is that **the inverse of a symmetric and invertible matrix is also symmetric.**

Mathematically:

```math
 \boxed{(A^{-1})^T=A^{-1}} 
```

### **Derivation**

We know that the product of a matrix and its inverse gives the identity matrix:

```math
 AA^{-1}=I 
```

Taking transpose on both sides:

```math
 (AA^{-1})^T=I^T 
```

Using the transpose property:

```math
 (A^{-1})^TA^T=I 
```

Since $(A)$ is symmetric:

```math
 A^T=A 
```

Therefore:

```math
 (A^{-1})^TA=I 
```

Multiplying both sides by $(A^{-1})$ on the right:

```math
 (A^{-1})^TAA^{-1}=IA^{-1} 
```

Simplifying:

```math
 \boxed{(A^{-1})^T=A^{-1}} 
```

### **Applying this property to MLR**

We already established that:

```math
 A=X^TX 
```

Since $(X^TX)$ is symmetric, its inverse is also symmetric.

Therefore:

```math
 \boxed{ [(X^TX)^{-1}]^T=(X^TX)^{-1} } 
```

This property will help us derive the final OLS equation.

### **4. Deriving the Final OLS Equation**

We previously obtained:

```math
 \beta^TX^TX=Y^TX 
```

Multiplying both sides by $((X^TX)^{-1})$ on the right:

```math
 \beta^TX^TX(X^TX)^{-1} = Y^TX(X^TX)^{-1} 
```

Since:

```math
 X^TX(X^TX)^{-1}=I 
```

We get:

```math
 \beta^T=Y^TX(X^TX)^{-1} 
```

Now, taking transpose on both sides:

```math
 (\beta^T)^T= [Y^TX(X^TX)^{-1}]^T 
```

Using the transpose property:

```math
 (ABC)^T=C^TB^TA^T 
```

We get:

```math
 \beta= [(X^TX)^{-1}]^TX^T Y 
```

From the symmetric inverse property:

```math
 [(X^TX)^{-1}]^T=(X^TX)^{-1} 
```

Substituting:

```math
 \boxed{ \beta=(X^TX)^{-1}X^TY } 
```

Final OLS Equation

This is known as the **Ordinary Least Squares (OLS) Solution or Normal Equation**. It calculates the regression coefficients that minimise the sum of squared residuals, provided $(X^TX)$ is invertible.

### **5. Important Equations – Quick Revision**

| Concept                | Equation                    |
| ---------------------- | --------------------------- |
| Symmetric matrix       | $(A^T=A)$                 |
| Matrix inverse         | $(AA^{-1}=I)$             |
| Transpose of product   | $((AB)^T=B^TA^T)$         |
| Symmetry of $(X^TX)$ | $((X^TX)^T=X^TX)$         |
| Symmetry of inverse    | $((A^{-1})^T=A^{-1})$     |
| OLS solution           | $(\beta=(X^TX)^{-1}X^TY)$ |

**Important note:** The inverse-based OLS formula requires $(X)$ to have full column rank. If this condition is not satisfied, the Moore–Penrose pseudoinverse can be used to obtain a least-squares solution.
