# Deep Learning-Lab3
## The main objective of the task is to perform the text classification on the same dataset by using three different models i.e., CNN, RNN and LSTM.
## By comparing all the accuracies we should decide which model is the best fit for a given particular dataset.

# WORKFLOW
## The workflow of the task is as follows.
### Importing the classes and the functions.
### Criminal dataset will be loaded and is split into train and test sets.
### Embedding layer is used as an input to the model.
### The model will be trained for 3 epochs as it leads to overfitting if we apply for more.
### AdamOptimizer is used for this model.

# DATASET
## This data set contains incidents derived from KC Crime Incident Reporting system. The data ranges from 1/1/2003 to 5/13/2015.

# PARAMETERS
### Date on which incident was happened
### Category of the crime incident
### Description of the incident
### Address where the incident has happened
### How the incident has been resolved

## By this, we estimate the accuracy of the model which is used to evaluate the performance of each model.
## Based on the accuracy of the model, we can say which is the best model for the text classification.
## Output Screenshots
### CNN Model
[[https://github.com/sudheesha93/Deep-Learning/blob/master/Lab3/CNN.png]]
### RNN Model
[[https://github.com/sudheesha93/Deep-Learning/blob/master/Lab3/RNN.png]]
### LSTM Model
[[https://github.com/sudheesha93/Deep-Learning/blob/master/Lab3/LSTM.png]]

# CONCLUSION
## By looking at the accuracies of the three models we can determine that CNN model performs better than other two.
## LSTM model stands at the second position which is somewhat closer to the CNN Model.