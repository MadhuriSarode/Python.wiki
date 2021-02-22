**Student ID**: 16294879

**ICP description**: Linear and multiple regression techniques applied on datasets(House prices and Restaurant revenue) and data analysis

**Objective**: 

1.Deleting the outlier datasets in the house prices dataset.

2.Building multiple regression model for Restaurant revenue prediction dataset.

3.Building the multiple regression model using only the top 5 correlated features to the target label for the Restaurant revenue prediction dataset.


**Source code** : https://github.com/MadhuriSarode/Python/tree/main/ICP5

**Video link**: https://drive.google.com/file/d/1DDncQiAH_xJA351T_2FWlPluNrOKOvFc/view?usp=sharing


***
## Design/Implementation
### 1.Delete all the outlier data for the GarageArea field (for the data set House Prices).
The below source code shows the regression model fit for training data. The outliers of the data are found and removed using the mean and standard deviation of the data. Also, a second solution that picks out the same set of outliers is given which is using the z-score method.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_1.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_2.png)

***

The below graph shows the output r-square and RMSE and the scatter plot of the data. We can see there are few outliers after 1100 data points.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_3.png)

***

Here we can see that the outliers above 1100 are removed.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_4.png)

***

**Output** : 

a.The R-square(a relative measure of fit) is 0.86 which is fairly very high indicating, the better the model fit to data.

b.The RMSE value is very low 0.023(an absolute measure of fit) shows a better fit.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_5.png)

***

### 2. Create Multiple Regression for the “Restaurant Revenue Prediction” dataset.
Here the source code shows the multiple regression model fit on the restaurant dataset. The target column is revenue and the model is fit considering all the column's correlation on the target feature. The test size and the random state of the data is adjusted to the best possible R-square value which is our goal whenever we try to build a model. 
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_6.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_7.png)

***

**Evaluating the performance using test dataset and visualize results**
This Scatter plot shows the training data points for which the model is fit.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_8.png)

***

**Heatmap of the correlation**
The following map shows what variables are correlated to what degree and also how they are correlated to the target feature.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_9.png)

***

### 3. Find top 5 most correlated features to the target label(revenue) 

The source code for finding top 5 correlated features 
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_14.png)

**Output:** 
The Top 5 features listed in descending order in the output.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_15.png)

We know the top 5 correlated features for target column revenue from the output. A new multiple regression model is built using these 5 features only and dropping other columns from the data frame.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_12.png)
Scatter plot of the data points and the regression line for the model fit using only highly correlated top 5 features.
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_13.png)


***
**Output:**

`Since this time just the highly correlated columns(more relevant and impacting on target feature) are used, a better R-square is obtained, meaning the model is well trained and more predictable `
![](https://github.com/MadhuriSarode/Python/blob/main/ICP5/ScreenShots/ICP5_11.png)
