# Assignment 3


[code](https://github.com/slcc2c/Deep_Learning_Mine/tree/master/Lab3)

# Report
## I.Introduction
I enjoyed using Keras a lot, it made TensorFlow make a lot more sense finally. I chose to use the Reuters dataset from the Keras internal sets because I am interested in how machine learning can be used to analyze the news. 
## II.Objectives
1. Implement the Text classification with RNNmodel with new data set which is not used in class
2.  Implement the Text classification with LSTMmodel with new data set which is not used in class
3.  Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models for comparison) and describe, which model is best for text classification based on your results
III.Approaches/Methods
I used Keras and TensorFlow. For loss function I chose MSE.
IV.Workflow
I first tried to do this using pure TensorFlow but through the help of the class source code I got my head around Keras and things clicked from there.
V.Datasets
I used the Reuters news category dataset, it has the text of different news stories and their category
VI.Parameters
Text
VII.Evaluation & Discussion
I used MSE to model loss and the internal TensorFlow methods to computer accuracy.
VIII.Conclusion
CNN
![](https://i.imgur.com/NDNBsf7.png)
LTSM
![](https://i.imgur.com/vWRcLmN.png)
RNN
![](https://i.imgur.com/uoPX5wq.png)
I got the same results for each despite using the appropriate	model layers.