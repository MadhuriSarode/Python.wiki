**Student ID** : 16294879

**ICP description**: discussNeural Network, Backpropagation, Activation Function,Linear Regression, Cost/Loss Functions, Gradient Descent (Optimization Algorithm) and Learning Rate.

**Objective**:

1.Plot the loss and accuracy for both training data and validation data using the history object in the source code.


2.Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.


3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.


4.Run the same code without scaling the images and check the performance?

**Source code** : https://github.com/MadhuriSarode/Python/tree/main/ICP9_DL

**Video link** : https://drive.google.com/file/d/11M_pseUUCVDvzOM5ElFJGLbhAPhUTenU/view?usp=sharing


***

### Question1
Using the plot function, we plot the accuracy and the loss rate. The source code is shown below

![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_1.png)

The plot of accuracy is shown below, as we can see, the accuracy of the trained model is not perfect, but still in the same shape as of the training data. The accuracy of the model using test data is little lower than that of the training dataset.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_2.png)

The loss is higher in the model with test dataset.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_3.png)

**Output**
![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_4.png)

***

### Question2

As we can see, the test data used for the model is 7, and the model pridicts that accurately.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_5.png)

**Output**
Shows the predicted output 7 which is the same as the input one.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_6.png)

***
### Question3
Using layers with sigmoid activation and the output also is as below. The accuracy has decreased a little bit from 0.98 to 0.97 after changing the activation layers from relu to sigmoid, and also adding more layers into it.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_7.png)

***
### Question4

The accuracy of the model is checked without the scaling of the images. As we can see the accuracy has decreased further although by a very small amount.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP9_DL/Documentation/ICP9_8.png)
