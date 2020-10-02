**In this chapter we have covered some of the most important concepts in Machine Learning. In the next chapters we will dive deeper and write**
**more code, but before we do, make sure you know how to answer the following questions:**

**1. How would you define Machine Learning?**

Machine Learning is when the computer learns from data and do its tasks without being explicitly programmed. 

**2. Can you name four types of problems where it shines?**

It shines on problems where:
1. using traditional approaches will be exhaustive or impractical
2. its impossible to be done by traditional approaches (comp vision, nlp)
3. the problem requires autonomous behavior
4. when the data is so big and getting insights from it is difficult without using ML

**3. What is a labeled training set?**

Labeled training set are training set used usually in supervised learning and as its name suggest, it has ground truth labels.


**4. What are the two most common supervised tasks?**

Common supervised tasks are classification and regression. 


**5. Can you name four common unsupervised tasks?**

1. Clustering
2. Visualization and Dimensionality Reduction
3. Anomaly and Novelty Detection
4. Association Rule Learning


**6. What type of Machine Learning algorithm would you use to allow a robot to walk in various unknown terrains?**

Reinforcement Learning would be the best option so that the robot would learn on itself how to walk on that unknown terrain. This is not possible with supervised since supervised learning requires labels. The problem is also complex for unsupervised but there might be a way. 

**7. What type of algorithm would you use to segment your customers into multiple groups?**

Clustering algorithm.

**8. Would you frame the problem of spam detection as a supervised learning problem or an unsupervised learning problem?**

Usually its framed as a supervised learning problem but I think it can also be a semi-supervised or unsupervised learning problem depending on specific use cases especially if the labels aren't that present. 

**9. What is an online learning system?**

An online learning system learns the data on a live system. 
 
**10. What is out-of-core learning?**

Out-of-core learning is under incremental learning but done offline. This is chosen when the dataset can't be accommodated as a whole by the system due to memory issues as such so the data will be chunked and trained by that chunked.
 
**11. What type of learning algorithm relies on a similarity measure to make predictions?**

Instance-based learning.

**12. What is the difference between a model parameter and a learning algorithm’s hyperparameter?**

Model Parameters are dependent on the model and changed while learning. On the other hand, learning algorithm's hyperparameter are variables not dependent on the model and are changed before training. This is often done to help the model perform well. 

**13. What do model-based learning algorithms search for? What is the most common strategy they use to succeed? How do they make 
 predictions?**

Model-based algorithms search for the "best model" by doing minimization. Common strategies are splitting the datasets, and regularization. They make predictions based on the parameters learned by the model, unlike the instance-based learning algorithm which uses a similarity measure.

**14. Can you name four of the main challenges in Machine Learning?**

Data Problems include
1. Insufficient Data
2. Poor Data 
3. Irrelevant Features
4. Nonrepresentative data (outliers/noise)

Algorithm Problems
1. Overfitting
2. Underfitting

**15. If your model performs great on the training data but generalizes poorly to new instances, what is happening? Can you name three possible solutions?**

If the model performs great on the training data but generalizes poorly to new instances, it is overfitting. 

This might be due to the complex structure of the model, lack of regularization, insufficient data or data mismatch. 
Thus, decreasing the features, increasing regularization, adding more data or checking the train-dev-test sets are the corresponding solutions. 

**16. What is a test set, and why would you want to use it?**

A test set is used to evaluate the model. 

**17. What is the purpose of a validation set?**

The validation is used to select the model and also we based here to diagnose the system. 

**18. What is the train-dev set, when do you need it, and how do you use it?**

Train-dev set is used to diagnose the model. It is also used to see if there's a data mismatch. 
You evaluate the dev set while training (e.g. dev/valid loss).

**19. What can go wrong if you tune hyperparameters using the test set?**

The model will be tuned to only and particularly on that set and thus won't generalize well. 