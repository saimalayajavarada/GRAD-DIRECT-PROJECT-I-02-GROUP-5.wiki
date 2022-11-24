# KNN - K Nearest Neighbour
KNN Algorithm has two phases : 
## 1. Training Phase

![image](https://user-images.githubusercontent.com/98067220/203721610-38edb707-e7fa-4533-97d8-2c1785457ef1.png)

* In the training phase the pixels obtained by the HOG Algorithm for the captured area of a particular given input image have been stored at the x coordinate.
* The y coordinate will contain all the details of the image.
* This is how we train the input image 
## 2. Testing Phase
![image](https://user-images.githubusercontent.com/98067220/203723557-a355def1-a5b5-4e02-a3f7-7eba3b8f4265.png)

* when we give a test image, its pixels will also be stored at the x coordinate(Xt) and we have to find out the y coordinate(Yt) i.e.,we have to find out the details of the test image
* To find Yt, for that we have to find the nearest neighbour to the test image.
* Assume there is an instance of space where there is a test instance and the rest all are the trained examples in the database. To find Yt we find the nearest neighbour using euclidean distance and assume the y coordinate of the nearest neighbour to be the Yt.
![image](https://user-images.githubusercontent.com/98067220/203722797-d04e8bb8-6de3-4b11-9cd5-4e55effb7ec1.png)
### Euclidean Distance Formula
* To find the distance between the test instance and all the instances in the dataset.
<img align="center" alt="coding" width="400" src="https://user-images.githubusercontent.com/98067220/203722911-61fb3d42-124a-4e82-aed5-33b1b1aa3eda.png">


 
