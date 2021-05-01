**Student ID**: 16294879

ICP description on types and applications of Autoencoder.

**Source code**:  https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Source/autoencoder.py

**Video link**: https://drive.google.com/file/d/1aiyipYet9l9rIEf9xj_fvE4abb5b5Ted/view?usp=sharing


***

## Task 1 : Add one more hidden layer to autoencoder

We added one more hidden layer for the encoder, where the previously encoded values from input data is passed as input to this hidden layer.
A decoder for the hidden encoder is also there.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_1.png)

### Output
![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_7.png)



***

## Task 2 : 2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib.

We used the autoencoder model to predict the data on the test data.
We plotted the input data and the reconstructed version of the image using the Matplotlib.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_2.png)

### Output:

![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_4.png)


***

## Task 3 : Repeat the question 2 on the denoisening autoencoder

### Introducing noise
![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_8.png)

The figures of noise introduced on them and reconstruction of original images

![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_5.png)


***

## Task 4 : plot loss and accuracy using the history object

The model loss before the prediction, once the model is trained

![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_3.png)

The model loss after the prediction is done on the test data

![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/ICP13_6.png)


### The model accuracy
![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/Screen%20Shot%202021-04-30%20at%2011.32.57%20PM.png)


The model accuracy for test data is lesser compared to training dataset.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP13_DL/Documentation/Screen%20Shot%202021-04-30%20at%2011.38.45%20PM.png)
