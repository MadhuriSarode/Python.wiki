Student ID: 16294879

ICP description: KMeans Clusteringand PCA

Objective:

1.Apply K means clustering in thedata set provided

2.Try feature scalingand then apply KMeans on the scaled features.

3.Apply PCA on the same dataset.Apply kMeans algorithm on the PCA result and report your observation

Source code : https://github.com/MadhuriSarode/Python/tree/main/ICP6

Video link:  https://drive.google.com/file/d/1Cp3-i0SylvolYX5Lg4OR8xgmiO3XwFbQ/view?usp=sharing


***

### 1.Apply K means clustering in thedata set provided below:

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_2.png)
**The source code is as follows which removes null values with kmeans clustering applied**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_3.png)
**Here we are doing feature scaling and applying kmeans on scaled features**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_4.png)
**Cluster identification for different sets of inputs**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_5.png)
**The elbow curve without feature selection** 

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_6.png)
**The elbow curve with feature selection showing the improvement on accuracy**


![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_7.png)
**Output shows the silhouette score for the above clustering and top 5 most correlated columns to the target variable.**
![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_8.png)

### 3.Apply PCA on the same dataset. Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

**The source code for PCA**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_9.png)
**The source code for kmeans on PCA**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_10.png)
**The elbow point on the graph**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_11.png)
**Output**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP6/Screenshots/ICP6_12.png)

**The score has definitely improved because of the kMeans algorithm on PCA**