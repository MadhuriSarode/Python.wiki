**Student ID**: 16294879

**ICP description** An introduction to types of ANNs and Recurrent Neural Network.

**Objective** :

1.Save the model and use the saved model to predict new text data 

2.Apply GridSearchCV on the source code provided in the class

3.Apply the code on spam data set available in the source code (text classification on the spam.CSV data set)

**Source code**: https://github.com/MadhuriSarode/Python/tree/main/ICP12_DL

**Video link**: https://drive.google.com/file/d/1VRWP2pSF5jajsAxcma2AYGzIZzGWOvNq/view?usp=sharing


***
## Task 1 : Save the model and use the saved model to predict on new text data 

For sentiment analysis, a model is built by training it with sentiment.csv file using the text and it's related sentiment.
The model is saved in h5 format so that the model can be built once and just loaded and used everytime.
Any input text can be given which is tokenized and evaluated by the model for its positive/ negative /neutral emotion.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_1.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_2.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_3.png)

### Output : Text - (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”) As we can see in the output, along with the loss is 74.88% and accuracy is 67.69% of the model.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_4.png)

***

## Task 2 : Apply GridSearchCV on the source code provided in the class

GridSearchCV helps to loop through predefined hyperparameters and fit (model) on the training set. So, the best parameters from the listed hyperparameters can be selected.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_5.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_6.png)


### Output : The loss =0.7529 and accuracy=0.6723 of the model are shown. The best accuracy is picked out of 2 epochs.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_7.png)



***
## Task 3 : Apply the code on the spam data set available in the source code

The source code is the same as for task1, but using spam dataset. The model was trained using, spam dataset. The model building process and evaluation of the model is the same for sentiment.csv. 

![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_8.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_9.png)


### Output : The accuracy of the model is 98.15%. AS we can see, the spam dataset gave better accuracy for the model trained.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP12_DL/Documentation/ICP12_10.png)
