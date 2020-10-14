**1. What is the fundamental idea behind Support Vector Machines?** <br>
The idea here is that aside from the decision boundary itself, there are two margins in both sides.

**2. What is a support vector?** <br>
This fully determines the decision boundary and support vectors are the ones found inside the "street" and also including the ones in the edge of the margins.

**3. Why is it important to scale the inputs when using SVMs?** <br>
It is important to scale inputs because SVM is sensitive to scales in a sense that if we don't do scaling, the decision boundaries along with the margins may conform to the axis that has greater influence or scale. 

**4. Can an SVM classifier output a confidence score when it classifies an instance? What about a probability?** <br>
Confidence score can be computed given the distance between the decision boundary and the test instance. 
Geron's answer for probability: "If you set probability=True when creating an SVM in Scikit-Learn, then after training it will calibrate the probabilities using Logistic Regression on the SVM’s scores (trained by an additional fivefold cross-validation on the training data). This will add the"

**5. Should you use the primal or the dual form of the SVM problem to train a model on a training set with millions of instances and hundreds of features?** <br>
Primal.

**6. Say you’ve trained an SVM classifier with an RBF kernel, but it seems to underfit the training set. Should you increase or decrease γ (gamma)? What about C?** <br>
We should increase C and gamma.

