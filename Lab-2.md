# Assignment 2


[code](https://github.com/slcc2c/Deep_Learning_Mine/tree/master/Lab2)
## I.Introduction
**Task**: Implement the Text classification with CNN model with new data set (minimum 5 classes) which is not used in class
I modified the ICE 4 and used some additional open source code for importing scikit datasets. I used the scikit dataset 20 newsgroups. 
II.Objectives.
Predict the usenet group a post came from after training a neural network on a collection of posts from 20 different usenet newsgroups.  Try not to overfit. 
III.Approaches/Methods
Convolutional Neural Network using the techniques covered in the 4th lecture. Uses extra layers like pooling and dropout to improve performance. 
IV.Workflow
Same as ICE 4, creates a convolutional neural network, applies non-linearity , then applies max-pooling to the outputs. After that it combines all of the pooled features and applies the dropout tp improve the functionality of the neurons. At this point the prediction can be obtained and we can calculate loss and accuracy. 
V.Datasets
[Home Page for 20 Newsgroups Data Set](http://qwone.com/~jason/20Newsgroups/)
> The 20 Newsgroups data set is a collection of approximately 20,000 newsgroup documents, partitioned (nearly) evenly across 20 different newsgroups. To the best of my knowledge, it was originally collected by Ken Lang, probably for his Newsweeder: Learning to filter netnews paper, though he does not explicitly mention this collection. The 20 newsgroups collection has become a popular data set for experiments in text applications of machine learning techniques, such as text classification and text clustering.  

VI.Parameters
I chose the 5 computing related newsgroups to classify on: comp.graphics, comp.os.ms, windows.misc, comp.sys.ibm.pc.hardware, comp.sys.mac.hardware, comp.windows.x .
The parameters were the words within the posts. 
VII.Evaluation & Discussion
The model seemed to yield really good results, similar to what I saw in the ICE. 
VIII.Conclusion
This was a good learning experience. I thought training on more classes would be harder but tensors make in pretty easy to scale up to higher dimensions. 

![](https://github.com/slcc2c/Deep_Learning_Mine/blob/master/Lab2/Screen%20Shot%202017-11-17%20at%201.04.25%20AM.png)
