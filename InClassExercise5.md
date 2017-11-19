## Deep Learning-InClassExercise5
## Sudheesha Reddy
## Class Id:26
# Task
## Change the dataset being used in the use case explain in the class.
  ## Write down the code to save the graph then plot the graph in tensorboard
  ## Write down the code to save accuracy and loss then plot accuracy and loss in tensorboard
  ## Change the parameters like Learning rate
  ## Change the n_input and n_hidden parameter and plot the result to see the change, also see the printed version changed.
  ## Change the optimizer and plot to see the result
  ## Change the code from one stack LSTM to two layer stack LSTM then see the result
## Changing the dataset and running the code
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/2.png]]
## Code to save the graph
### I have defined a FileWriter and SummaryWriter in tensor board where the overall Summary is written to file path “./graphs/rnn”
### SummaryWriters over loss and accuracy are merged and written to the above file path.
### my_writer = tf.summary.FileWriter("./graphs/rnn") with tf.Session() as session
## Changing the model parameters
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/3.png]]
## Increasing n_input and n_hidden
## As we decrease the learning_rate of the model the accuracy is decreased and loss is increased
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/4.png]]
## Decreasing n_input and n_hidden
## As we decrease the learning_rate of the model the accuracy is increased and loss is decreased
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/5.png]]
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/6.PNG]]
## The optimizer has been changed from RMSOptimizer to AdagradDAOptimizer. 
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/6-1.PNG]]
## one stack LSTM to two layer stack LSTM
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/7.PNG]]
## TensorBoard Screenshots
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/1.png]]
### for Accuracy and loss
[[https://github.com/sudheesha93/Deep-Learning/blob/master/ICE5/Docuemntation/2-2.jpg]]