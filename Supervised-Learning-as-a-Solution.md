Since unsupervised learning provided poor results, supervised learning was then looked at to see if there were any viable solutions. Since this approach was initially avoided due to ‘dirty’ data found in the MongoDB database, the data needed to be cleaned up. After some data exploration, certain blocks of records that were known to contain incorrect labels were discarded. Other records that were incorrect were notified to the open-source compliance officer to correct in the MongoDB database. Even though there may be some dirty data found in the dataset, the addition of the new dataset found online, and data created from synthetic data generation helps offset this problem. The continuation of the ML experiment needs to have this issue considered when comparing results. 

Three different ML models were considered initially for the supervised learning portion of the experiment. They were the Naïve Bayes classifier, a logistic regression model and a fastText model. The fastText model was chosen since the model was already being used to classify specific licenses for comment blocks. The two traditional machine learning models were chosen since they are known to perform well on NLP tasks and were used to compare against the fastText model. 

Since the dataset that is being used is relatively small, 3-fold cross-validation was used to train and tune hyperparameters for the logistic regression model. Cross validation is a technique where the training set can be used for both training and validation. The dataset is first split into k groups (folds), then one group is taken as the validation dataset and the remaining datasets become training. Once the model has trained, the model is then tested on the validation dataset and metrics are recorded. After this, another group becomes the validation dataset and the remaining become part of the training set. This is done k times until every group has been the validation dataset. The metrics recorded for each evaluation are then averaged out to see how well the model has performed. A method called Random Search Cross Validation was used to determine the best hyperparameters (parameters set before model training) to determine the best general hyperparameters to tune on. Then another technique called Grid Search Cross Validation was used to find the best values for these hyperparameters. The Naïve Bayes classifier did not undergo hyperparameter tuning since it did not have hyperparameters to tune upon (excluding smoothing parameter) but the fastText model had automatic hyperparameter tuning, so Random Search and Grid Search was not necessary to use. Multiple metrics were recorded including training accuracy, validation/test accuracy (data the model has not seen), precision, recall and f1-score. A confusion matrix was also created for each model to visually see the false positives and false negatives from the testing of each model on the test dataset. Table 1, Table 2, Table 3 and Table 4 record the classification various statistics obtained for each model. Figure 7, Figure 8 and Figure 9 showcases the confusion matrices.

Table 1: Metrics obtained from the fastText supervised learning model on the test dataset

|| Precision   |      Recall      |  F1-Score | Support |
|-|----------|:-------------:|------:|--:|
|Invalid Comment Blocks (0)| 98% |  96% | 97% |3770|
|Valid Comment Blocks (1)| 97% | 98% |   97% |4208|
|Accuracy| - | - |  97% |7978|
|Macro Avg| 97% | 97% |   97% |7978|
|Weighted Avg| 97% | 97% |   97% |7978|

Table 2: Metrics obtained from the Logistic Regression supervised learning model on the test dataset

|| Precision   |      Recall      |  F1-Score | Support |
|-|----------|:-------------:|------:|--:|
|Invalid Comment Blocks (0)| 92% |  95% | 94% |3770|
|Valid Comment Blocks (1)| 96% | 93% |   94% |4208|
|Accuracy| - | - |  94% |7978|
|Macro Avg| 94% | 94% |   94% |7978|
|Weighted Avg| 94% | 94% |   94% |7978|

Table 3: Metrics obtained from the Naïve Bayes supervised learning model on the test dataset

|| Precision   |      Recall      |  F1-Score | Support |
|-|----------|:-------------:|------:|--:|
|Invalid Comment Blocks (0)| 91% |  92% | 91% |3770|
|Valid Comment Blocks (1)| 92% | 92% |   92% |4208|
|Accuracy| - | - |  92% |7978|
|Macro Avg| 92% | 92% |   92% |7978|
|Weighted Avg| 92% | 92% |   92% |7978|

Table 4: Training and test accuracy of 3 supervised ML models

|| fastText   |      Logistic Regression      |  Naive Bayes |
|-|----------|:-------------:|------:|
|Training Accuracy| 96.8% |  95.2% | 92.7% |
|Test Accuracy| 97.1% | 93.8% |   91.7% |

![](https://github.com/thanusiv/Open-Source-License-Validator/blob/master/images_for_report/fast_text_confusion_matrix.png)

Figure 7: Confusion matrix of fastText model

![](https://github.com/thanusiv/Open-Source-License-Validator/blob/master/images_for_report/logistic_regression_confusion_matrix.png)

Figure 8: Confusion matrix of Logistic Regression model

![](https://github.com/thanusiv/Open-Source-License-Validator/blob/master/images_for_report/naive_bayes_confusion_matrix.png)

Figure 9: Confusion matrix of Naïve Bayes model

As seen by the support column from the tables, the test dataset was the same across all three models, thus the metrics can be compared directly against each other. From the data, the fastText model has outperformed the Logistic Regression and Naïve Bayes model by a considerable margin in all metrics. The confusion matrices show that the number of false positives is much smaller with the fastText than that of the two traditional models (100 misclassifications compared to 300+ misclassifications). The fastText model is also very fast in training and predictions, which satisfies the speed constraint.