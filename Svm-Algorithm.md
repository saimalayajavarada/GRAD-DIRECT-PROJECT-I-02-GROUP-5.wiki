## Support Vector Machine Algorithm for Face Detection
Face recognition is a K class problem. where K is the number of known
individuals; and support vector machines (SVMs) are a binary classification method. By reformulating the face recognition problem and reinterpreting the output of the SVM classifier. we developed a SVM -based
face recognition algorithm. The face recognition problem is formulated
as a problem in difference space. which models dissimilarities between
two facial images. 
 Introduction
Face recognition has developed into a major research area in pattern recognition and computer vision. Face recognition is different from classical pattern-recognition problems such
as character recognition. In classical pattern recognition. there are relatively few classes,
and many samples per class. With many samples per class. algorithms can classify samples
not previously seen by interpolating among the training samples. On the other hand, in
804 P. J Phillips
face recognition, there are many individuals (classes), and only a few images (samples) per
person, and algorithms must recognize faces by extrapolating from the training samples.
In numerous applications there can be only one training sample (image) of each person.
Support vector machines (SVMs) are formulated to solve a classical two class pattern
recognition problem. We adapt SVM to face recognition by modifying the interpretation
of the output of a SVM classifier and devising a representation of facial images that is
concordant with a two class problem. 
Traditional SVM returns a binary value, the class of
the object. To train our SVM algorithm, we formulate the problem in a difference space,
which explicitly captures the dissimilarities between two facial images. This is a departure
from traditional face space or view-based approaches, which encodes each facial image as
a separate view of a face.
In difference space, we are interested in the following two classes: the dissimilarities between images of the same individual, and dissimilarities between images of different people. These two classes are the input to a SVM algorithm. A SVM algorithm generates a
decision surface separating the two classes. For face recognition, we re-interpret the decision surface to produce a similarity metric between two facial images. This allows us to
construct face-recognition algorithms.
We demonstrate our SVM-based algorithm on both verification and identification applications. In identification, the algorithm is presented with an image of an unknown person.
The algorithm reports its best estimate of the identity of an unknown person from a database
of known individuals. In a more general response, the algorithm will report a list of the most
similar individuals in the database. In verification (also referred to as authentication), the
algorithm is presented with an image and a claimed identity of the person. The algorithm
either accepts or rejects the claim. Or, the algorithm can return a confidence measure of the
validity of the claim.

#### Support Vector Machine Algorithm
Support Vector Machine or SVM is one of the most popular Supervised Learning algorithms, which is used for Classification as well as Regression problems. However, primarily, it is used for Classification problems in Machine Learning.

The goal of the SVM algorithm is to create the best line or decision boundary that can segregate n-dimensional space into classes so that we can easily put the new data point in the correct category in the future. This best decision boundary is called a hyperplane.

SVM chooses the extreme points/vectors that help in creating the hyperplane. These extreme cases are called as support vectors, and hence algorithm is termed as Support Vector Machine. Consider the below diagram in which there are two different categories that are classified using a decision boundary or hyperplane:
![image](https://user-images.githubusercontent.com/98067220/232631654-e04adffd-b3a3-4314-a068-953a7dd9c7c1.png)

**Example:** SVM can be understood with the example that we have used in the KNN classifier. Suppose we see a strange cat that also has some features of dogs, so if we want a model that can accurately identify whether it is a cat or dog, so such a model can be created by using the SVM algorithm. We will first train our model with lots of images of cats and dogs so that it can learn about different features of cats and dogs, and then we test it with this strange creature. So as support vector creates a decision boundary between these two data (cat and dog) and choose extreme cases (support vectors), it will see the extreme case of cat and dog. On the basis of the support vectors, it will classify it as a cat. Consider the below diagram:

![image](https://user-images.githubusercontent.com/98067220/232631843-500bba8c-660e-4bef-b16f-114897074d24.png)

SVM algorithm can be used for Face detection, image classification, text categorization, etc.

#### Types of SVM
SVM can be of two types:

**Linear SVM:** Linear SVM is used for linearly separable data, which means if a dataset can be classified into two classes by using a single straight line, then such data is termed as linearly separable data, and classifier is used called as Linear SVM classifier.
**Non-linear SVM:** Non-Linear SVM is used for non-linearly separated data, which means if a dataset cannot be classified by using a straight line, then such data is termed as non-linear data and classifier used is called as Non-linear SVM classifier.

#### Hyperplane and Support Vectors in the SVM algorithm:
**Hyperplane:** There can be multiple lines/decision boundaries to segregate the classes in n-dimensional space, but we need to find out the best decision boundary that helps to classify the data points. This best boundary is known as the hyperplane of SVM.

The dimensions of the hyperplane depend on the features present in the dataset, which means if there are 2 features (as shown in image), then hyperplane will be a straight line. And if there are 3 features, then hyperplane will be a 2-dimension plane.

We always create a hyperplane that has a maximum margin, which means the maximum distance between the data points.

**Support Vectors:**

The data points or vectors that are the closest to the hyperplane and which affect the position of the hyperplane are termed as Support Vector. Since these vectors support the hyperplane, hence called a Support vector.

#### How does SVM works?
**Linear SVM:**

The working of the SVM algorithm can be understood by using an example. Suppose we have a dataset that has two tags (green and blue), and the dataset has two features x1 and x2. We want a classifier that can classify the pair(x1, x2) of coordinates in either green or blue. Consider the below image:
![image](https://user-images.githubusercontent.com/98067220/232640497-28cada3c-0d16-4bf4-8b4b-a866d1c80ac7.png)


So as it is 2-d space so by just using a straight line, we can easily separate these two classes. But there can be multiple lines that can separate these classes. Consider the below image:
![image](https://user-images.githubusercontent.com/98067220/232640610-140745fb-20d5-4944-8e72-d643aeb3e770.png)

Hence, the SVM algorithm helps to find the best line or decision boundary; this best boundary or region is called as a hyperplane. SVM algorithm finds the closest point of the lines from both the classes. These points are called support vectors. The distance between the vectors and the hyperplane is called as margin. And the goal of SVM is to maximize this margin. The hyperplane with maximum margin is called the optimal hyperplane.
![image](https://user-images.githubusercontent.com/98067220/232640726-d6201528-924b-4e76-a63d-d7e196f069ad.png)

**Non-Linear SVM:**

If data is linearly arranged, then we can separate it by using a straight line, but for non-linear data, we cannot draw a single straight line. Consider the below image:
![image](https://user-images.githubusercontent.com/98067220/232640978-dc6c7374-7c10-4490-abb2-c4dcd416dfd9.png)

So to separate these data points, we need to add one more dimension. For linear data, we have used two dimensions x and y, so for non-linear data, we will add a third dimension z. It can be calculated as:

z=x2 +y2
By adding the third dimension, the sample space will become as below image:
![image](https://user-images.githubusercontent.com/98067220/232641414-0af434bd-25dd-4496-af54-5d2e59e57260.png)


So now, SVM will divide the datasets into classes in the following way. Consider the below image:
![image](https://user-images.githubusercontent.com/98067220/232641531-2929b3c5-234f-4891-a750-85e1b024bbff.png)


Since we are in 3-d Space, hence it is looking like a plane parallel to the x-axis. If we convert it in 2d space with z=1, then it will become as:
![image](https://user-images.githubusercontent.com/98067220/232641663-f4ceb42c-5ff0-4554-9a3a-b4605bdbba1f.png)


Hence we get a circumference of radius 1 in case of non-linear data.