Student ID: 16294879

ICP description: An introduction to Deep Learning programming on Keras, some of the applications of the Deep Learning in the area of vision and NLP

Objective:

1. Add moreDense layersto the existing code and check howthe accuracy changes.

2. Change the data source to Breast Cancerdataset and make required changes.Report accuracy of the model.

3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy.

Source code : https://github.com/MadhuriSarode/Python/tree/main/ICP8_DL

Video link : https://drive.google.com/file/d/1RaYKjvzuJK8QNnmzP-wzleCzr0b_tqrs/view?usp=sharing


***

### Question1
The below source code shows the layers added to the model. The many new network points in the middle of output and input.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP8_DL/Documentation/ICP8_1.png)


The accuracy of the model without the layers added is more compared to the model with many layers.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP8_DL/Documentation/ICP8_5.png)


### Question2

When the dataset changes to a new one, the breast cancer dataset, we replace the diagnosis column with numerical data from the alphabetical one for calculations.
The accuracy is as shown in the output.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP8_DL/Documentation/ICP8_2.png)


### Breast cancer dataset

The below dataset shows the nonnumerical column.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP8_DL/Documentation/ICP8_3.png)


### Question3

With normalization using standard scalar, the accuracy decreases.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP8_DL/Documentation/ICP8_4.png)

