Supervised learning is a broad category within machine learning that deals with mapping inputs to outputs to create input-output pairings. The inputs called features and outputs called labels used to develop a machine learning algorithm is called a training dataset. A supervised learning algorithm would analyze both the features and labels of the dataset and would learn to produce an appropriate mapping function that would map the given inputs to the corresponding output. Ideally, the supervised learning model can then infer the output of given input data that it has not seen before. This requires the model to generalize on the data that it is seeing during training to correctly determine unseen data. An example of a supervised learning model’s output can be seen in Figure 1. 

![](https://static.javatpoint.com/tutorial/machine-learning/images/classification-algorithm-in-machine-learning.png)

Figure 1: A visualization of a supervised learning algorithm’s output (Javatpoint, n.d.) 

Supervised learning can be broken down into regression and classification. Problems that involve regression attempt to predict a continuous-valued output such as the housing prices in Ottawa or the value of a stock the next trading day. Classification problems try to predict a discrete number of values such as whether a picture is a picture of a dog or of a cat which is often called binary classification (2 distinct outputs). Another type of classification is multi-label classification where there are more than 2 outputs such as predicting the type of cancer an individual has. 

A common supervised learning model is linear regression. Linear regression attempts to find the line of best fit on a set of datapoints. It is used for regression since it tries to model a target value based on specific input values which are independent variables. Once a linear function has been found, new predicted outputs can then be obtained given new inputs.


Another common supervised learning model is called logistic regression. It uses regression to predict a continues probability, ranging from 0 to 1 of a data sample belonging to a specific category or class. Based on that probability, the sample is then classified which makes this model ultimately a classification algorithm. Internally, the model attempts to find coefficients for the features found in the training set which are then multiplied by values of the inputs and then passed into a sigmoid function to obtain the probability. It is known for its use in binary classification but can be used in multi-variable classification using the multinomial logistic regression model. 

![](https://qph.fs.quoracdn.net/main-qimg-6ab7369356c16f17ac39fbb83d5d56c1)

Figure 2: The sigmoid function that is used within the logistic regression algorithm (Quora, n.d.)

The Naive Bayes classifier is a supervised machine learning algorithm that leverages Bayes’ Theorem to make predictions and classifications. Bayes’ Theorem is the basis of a branch of statistics called Bayesian Statistics where prior knowledge is considered before predicting new probabilities. The equation that defines Bayes’ Theorem is shown in Eqn. (1).
P(A│B)=  (P(B│A)*P(A))/(P(B))                                                                     (1)
where P(A|B) is the probability that event A will happen given that event B already happened, P(B|A) is the probability that event B will happen given that event A already happened, P(A) is the probability that event A will happen and P(B) is the probability that event B will happen. This classifier assumes that data points are all independent events which is not always the case. The Naive Bayes classifier is often used in text classification such as in email spam filters where it is used to determine whether certain words indicate that an email is spam or not.

fastText is an open-source, lightweight library that is often used for text classification which was created by Facebook’s AI Research lab. It transforms text into continuous vectors that can be used for any NLP related task. The model contains complex logic that allows it to train on a very large dataset very quickly and make fast predictions, hence the name. The fastText model can also be used to create word embeddings as well and posses the ability to automatically optimize its hyperparameters (parameters set before training) so that it is fine tuned to the dataset that it is trained on.

