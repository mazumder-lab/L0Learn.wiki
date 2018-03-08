The main function in L0Learn is the `fit` function which has the following interface and default values:
```R
L0Learn.fit(X,y, Loss="SquaredError", Penalty="L0", Algorithm="CD", MaxSuppSize=100, NLambda=100)
```
* **X** is the data matrix and **y** is the response vector
* **Loss** specifies the loss function. L0Learn currently supports the following problems:

    | Problem  | Loss |
    | ------------- | ------------- |
    |  Linear Regression | SquaredError  |
    | Logistic Regression  | Logistic  |
    | Squared Hinge-based Classification  | SquaredHinge |

* **Penalty**: The following three penalties are possible "L0", "L0L2", and "L0L1". Note: When using "L0L2" and "L0L1", the number of grid points for the parameter gamma should be specified using the parameter `Ngamma`. Moreover, for "L0L2", the maximum and minimum values of gamma should be specified using `GammaMax` and `GammaMin`, respectively. The Lambda_0 and Lambda_1 grid values are data-dependent and and are selected automatically by L0Learn.
* **Algorithm**: The choice of the optimization algorithm can have significant effect on the quality of the solutions. Currently, we support the following two algorithms:
    * **CD**: A Coordinate Descent-type algorithm with all the tweaks and heuristics discussed in our paper.
    * **CDPSI**: This algorithm combines Coordinate Descent and Local Combinatorial Search to escape weak local minima. It typically leads to higher-quality solutions compared to CD, at the cost of additional running time.  This is the CD-PSI(1) algorithm introduced in our paper. 
* **MaxSuppSize** specifies the maximum support size in the regularization path after which the algorithm terminates. The toolkit's internals optimize the running time based on this parameter (this choice can affect the type of optimization algorithm used). We recommend experimenting with small values first (e.g., 5% of p) as L0-regularization typically selects a small portion of the features.
* **NLambda** is the number of Lambda grid points. Note: The actual values of Lambda are data-dependent and are computed automatically by the algorithm.

## A Simple Demonstration

To demonstrate how L0Learn works we will generate the following dummy dataset
* A 500x1000 design matrix X with iid standard normal entries
* A 1000x1 vector B with the first 10 entries set to 1 and the rest are zeros.
* A 500x1 vector e with iid standard normal entries
* Set y  = XB + e
```R
set.seed(1) # fix the seed to get a reproducible result
X = matrix(rnorm(500*1000),nrow=500,ncol=1000)
B = c(rep(1,10),rep(0,990))
e = rnorm(500)
y = X%*%B + e
```
Our objective is to use L0Learn to recover the true vector B by examining X and y only. First we load L0Learn:
```
library(L0Learn)
```
For this example, we are going to fit an L0-regularized model with CD and signal the algorithm to stop when the support size reaches 50. This can be done by executing:
```R
fit = L0Learn.fit(X, y, Loss="SquaredError", Penalty="L0", Algorithm="CD", MaxSuppSize=50)
```
This will generate solutions for a sequence of Lambda values. To view the path of Lambda values along with the associated support sizes, we execute:
```R
print(fit)
```
Now to print the learned vector B for a specific solution in the path, we use the function `L0Learn.coef(fit,index)` which takes the object fit as the first parameter and the index of the solution in the path as the second parameter. Note that (in this example) the solution at index 7 has a support of size 10. We can print this solution as follows
```R
print(L0Learn.coef(fit,7))
```
This prints the non-zero coefficients along with the intercept term. We can also make predictions using a specific solution in the grid using the `L0Learn.predict(fit,x,index)` where x is a testing sample (vector or matrix). For example, to predict the response for the samples in the data matrix X using the solution at index 7 we call the prediction function
```R
L0Learn.predict(fit,X,7)
```
We have demonstrated the simple case of using an L0 penalty alone. On real datasets typically the L0L2 and L0L1 penalties lead to better performance. Also, using CDPSI instead for CD for optimization can lead to significant improvements, especially when the features are highly correlated. 