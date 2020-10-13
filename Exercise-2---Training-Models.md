**1. Which Linear Regression training algorithm can you use if you have a training set with millions of features?** <br>
We can use Linear Regression with any of Batch GD, SGD or Mini-batch depending on the size of our memory at some point. 

**2. Suppose the features in your training set have very different scales. Which algorithms might suffer from this, and how? What can you do about it?** <br>
Gradient Descent will suffer from this as it will cause the cost function to be elongated so it will take more time to converge.
Do feature scaling such as using StandardScaler(). <br>
Regularized models will also suffer because it tends to penalize smaller values than large values; thus leading it to be ignored. The final result will lead to suboptimal solution.

**3. Can Gradient Descent get stuck in a local minimum when training a Logistic Regression model?** <br>
No, because the cost function used there is convex where there is only one minimum -- global minimum.

**4. Do all Gradient Descent algorithms lead to the same model, provided you let them run long enough?** <br>
No,  not all. It depends on the starting point if the cost function is concave. If the cost function is convex, SGD and Mini-batch will bounce around the optimum unless we reduce overtime the learning rate.

**5. Suppose you use Batch Gradient Descent and you plot the validation error at every epoch. If you notice that the validation error consistently goes up, what is likely going on? How can you fix this?** <br>
if it consistently goes up, at the very start, there is something wrong with the implementation or it is diverging due to a large leraning rate. If the latter is true, then we can reduce the learning rate. However, if it's at some point in the training, it means that the model starts to overfit. 

**6. Is it a good idea to stop Mini-batch Gradient Descent immediately when the validation error goes up?** <br>
No. Mini-batch gradient descent tends to bounce around so the first time it goes up won't be an indication that it's overfitting. 

**7. Which Gradient Descent algorithm (among those we discussed) will reach the vicinity of the optimal solution the fastest? Which will actually converge? How can you make the others converge as well?** <br>
The fastest might be SGD or Mini-batch. However, SGD bounces a lot than Mini-batch though. We can make them converge by addressing the problems like overfitting and adding enough regularization or gradually reducing the learning rate. 

**8. Suppose you are using Polynomial Regression. You plot the learning curves and you notice that there is a large gap between the training error and the validation error. What is happening? What are three ways to solve this?**<br>
This is case to case basis. <br>
If the plot shows that the training error is also high, then the model is underfitting. What we can do is to add features or make the model more complex. <br>
If the plot shows overfitting, then we can add data, add regularization or reduce the number of features in the model--make the model less complex.

**9. Suppose you are using Ridge Regression and you notice that the training error and the validation error are almost equal and fairly high. Would you say that the model suffers from high bias or high variance? Should you increase the regularization hyperparameter α or reduce it?** <br>
The model is suffering from high bias, it's underfitting. If it's underfitting, and the regularization parameter is α or lambda, then we can reduce it.

**10. Why would you want to use:** <br>
**a. Ridge Regression instead of plain Linear Regression (i.e.,without any regularization)?** <br>
We can use Ridge Regression if the plain Linear Regression results are overfitting.

**b. Lasso instead of Ridge Regression?**<br>
We use Lasso if only few features are useful since they tend to reduce useless features to zero.

**c. Elastic Net instead of Lasso?**
Elastic Net is preferable than Lasso since Lasso may behave erratically when the number of features is greater than the number of instances or when features are strongly correlated. 

**11. Suppose you want to classify pictures as outdoor/indoor and daytime/nighttime. Should you implement two Logistic Regression classifiers or one Softmax Regression classifier?**
Two Logistic Classifiers. Softmax Regression is multiclass but not multioutput nor multilabel.