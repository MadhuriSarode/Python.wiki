**Student ID**: 16294879

**ICP description** : An introduction to types of ANNs and Recurrent Neural Network.

**Objective** :

1. Report how the performance changed after adding convolutional input layers.

2. Predict the first 4 images of the test data using the above model.

3. Visualize Loss and Accuracy using the history object.


**Source code**: https://github.com/MadhuriSarode/Python/tree/main/ICP11_DL/Source/DeepLearning_Lesson4

**Video link**:  https://drive.google.com/file/d/1oTsrdlHn2mmxBpKNIQPR_MqI85fAg4oI/view?usp=sharing


***


## Task 1 : Report how the performance changed after adding convolutional input layers.

Before adding the CNN layers, the accuracy of the given source code is 65.69%


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_2.png)


### Output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_3.png)



And after adding the layers in the source code, it is as follows.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_4.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_5.png)


### Output : The accuracy is 69.24 %


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_8.png)


## Therefore the accuracy has definitely increased from 65.69% to 69.24 %




***




## Task 2 : Predict the first 4 images of the test data using the above model. Then, compare with the actual label for those 4 images to check whether or not the model has predicted correctly.

Once the model is trained, we use it to predict it using test data. As we can see, the images predicted vs the actual images are as follows.
However, not all the time are the images predicted correctly. This shows that the model is not 100% correct.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_6.png)

Output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_8.png)


***

## Task 3 : Visualize Loss and Accuracy using the history object

To visualize the loss and accuracy, we use the history object which contains the data/ output from the model fit. The more the accuracy, the better the model is. The loss and accuracy are calculated by training the model with training data and then testing it using test data.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_6.png)


The below plot shows the loss value where it is lesser for test data.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_10.png)


The below plot shows the accuracy values which is higher for the test data.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_9.png)

***


## Bonus Question : Predict the first 4 images of the test data using the above model h5.

The model is saved and loaded in h5 format so that every time it does not have to be fit. The h5 model contains weights classifications and needed information which makes the model load easily without training it every time.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_7.png)

As we can see, once the model has been converted to .h5 format too, it predicts the images correctly.
The last 4 predictions are due to model in h5 format.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP11_DL/Documentation/ICP11_DL/ICP11_11.png)