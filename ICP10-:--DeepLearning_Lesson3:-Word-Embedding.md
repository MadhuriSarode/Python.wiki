**Student ID**: 16294879

**ICP description** : An introduction to types of ANNs and Recurrent Neural Network.

**Objective** :
1. Find the mistakes in the sentiment analysis code and explain why they need to be corrected to be able to get the code run.
2. Add embedding layer to the model, to check for any improvement.
3. Apply the code on 20_newsgroup data and check for results.

**Source code** : https://github.com/MadhuriSarode/Python/tree/main/ICP10_DL

**Video link** : https://drive.google.com/file/d/1p7vGEFwe_bmUM_mmbwSniPoak8qBHpUw/view?usp=sharing


***

# In class programming

## Task1

There are two mistakes in the given source code.

1.The input dimension value is missing and since we have 2000 number words, which can be obtained using numpy.prod function, we need to replace it in input_dim parameter in adding model layers which is the Size of the vocabulary.

2.We have a multi-class classification problem, the activation function should be Softmax which is used for multi-classification in the Logistic Regression model. Here the outputs are mutually exclusive. Whereas Sigmoid is used for binary classification in the Logistic Regression model.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_1.png)

***


## Task2
Adding an embedding layer to the model, we see that the loss value has increased from 1.05 to 1.49 and the accuracy has dropped from 0.505 to 0.47.

We preprocess the data: Considering the review column from the dataset, extracting sentences, and tokenizing it.
Embedding captures some of the semantics of the input by placing semantically similar inputs close together in the embedding space.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_2.png)

**Output1**. : Where the predicted output is wrong


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_6.png)


The below plot shows the decline in accuracy and loss values.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_5.png)

**Output2** : Where the predicted output is right


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_11.png)
***


## Task3
Extracting the data 20_newsgroup data.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_7.png)

Training the model after preprocessing the data.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_8.png)


**Output:** Shows the loss and accuracy of the model and also the prediction


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_10.png)


**Plot:**
Shows the decline in loss and accuracy


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_9.png)

***

## Bonus question1

1.Plot the loss and accuracy using history object using plot function.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_3.png)

The plot of the model without embedding layer is as given below.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_5.png)

The plot of the model with the embedding layer is given below.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_9.png)
***
## Bonus question2
2.Predict over one sample of data and check what will be the prediction for that.

The source code for prediction is as follows using predict_classes function
![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_4.png)


As we can see, the actual prediction was 2, but the prediction predicted was 2. 
![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_11.png)

As we can see, the actual prediction was 6, but the prediction predicted was 12, which shows the inefficiency of the model and need to tain better. Sometimes the model can predict correctly too.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP10_DL/Documentation/ICP10_10.png)