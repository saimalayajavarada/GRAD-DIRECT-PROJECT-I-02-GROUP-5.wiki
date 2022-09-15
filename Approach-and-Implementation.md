FACE RECOGNITION APPROACH

To make a reliable facial recognition system various technique need to be implemented one after the other for detection, creating embeddings and recognition.

A. Multi-task Cascaded Convolutional Networks(MTCNN)
MTCNN is based on [15], it presents a method for facial detection and alignment in pictures. It consists of  3-part  CNN which can recognize landmarks on faces such as nose, forehead, eyes etc. There are 3 stages to mtcnn. In the first one, the image is resized to create a pyramid of images so detection for every size can be done then it is passed through a neural network known as P Net which gives coordinates of face and bounding box as output. In the second stage faces which are only partly visible are dealt with an R net is used  to give bounding boxes as output. The result from P net and  R net is mostly similar. In the third and final stage, an O net is applied which gives three outputs- coordinates, landmarks on face and confidence level of bounding boxes. After every stage, a non-max suppression method is used to remove bounding boxes with low confidence.

B. FaceNet
FaceNet [16] was presented in 2015 by a team of researchers from Google. The recognition, verification and clustering task for face identification was dealt with  uniquely. FaceNet employs neural networks and  a  “triple loss function” to achieve highly accurate results. The input given to the model is the detected face and the output is a  face embedding which is a vector containing 128 elements which represent unique features in this face. The deep CNN used is trained using a triplet loss function. It is based on the concept that feature vectors of identical faces will be more similar than of different faces. After the embeddings have been made simple machine learning techniques like k-NN, SVM can be used for identification.

 1)Triplet Loss: A triplet loss function  defines  two images of the same person(which contains one anchor) that should be more similar than images of a different person. This means the L2 distances of embeddings between the anchor and positive image is less than that of anchor and negative image.

 2)Training of CNN model: The CNN model is trained using “Stochastic Gradient descent” which aids optimisation of the triplet loss function. AdaGrant is used for learning  rates of every CNN layer. A ReLU activation function is used. FaceNet CNN architecture contains namely  two models as follows.
 a) Zeiler and Fergus Model
 b) Inception Model

 3)Evaluation of FaceNet:
• For correct classification- True accepts
TA(d) = {(i,j) C Psame, with D(xi,xj ) ≤ d	
• For incorrect classification – False accepts
TA(d) = {(i,j) C Pdiff, with D(xi,xj ) ≤ d.

IMPLEMENTATION OF THE CRIMINAL IDENTIFICATION SYSTEM

To implement FaceNet one can use various open-source models which are pre-trained or train a model on their own dataset. The most famous open-source FaceNet model is OpenFace which is trained using PyTorch another one is known as “FaceNet by David Sandberg” which is trained using TensorFlow. For the purpose of the Criminal Identification system “FaceNet by Hiroki Taniai,” a pre-trained Keras model is used. This Keras model was trained  on “MS-celeb-1M dataset”. For the criminal Identification System, a “Criminals Dataset” is used which  contains  around 200 snapshots of most wanted  criminals  in  the world. These pictures are clicked at  various angles, poses  and illumination with/without headgear, sunglasses, accessories etc. Some pictures also have no  visible  faces. The data set is divided into two parts: a training set and a validation/test set. The step-wise implementation is-

A. Face Detection
MTCNN was directly implemented using the MTCNN library by “ipazc/mtcnn project”. All images were loaded as  a NumPy array and converted to RGB values. Then an MTCNN face detector class was made to detect faces in the image. The output was a list of bounding boxes  where  length and width were identified from the x and  y-axis.  After faces from all images have been detected they are stored as a compressed file.

B. Face Embeddings
Face embeddings need to be created  so  comparisons  with different vectors can be done. This is the step where the FaceNet model was used for creating embeddings. After loading the compressed file of detected faces the  pixel  values need to be standardized as it is required for FaceNet.The pre-trained Keras facenet model is  loaded.  Each face is enumerated to find its prediction  and  embedding from the train and test set. The embeddings were saved as a compressed NumPy array.

C. Face Classification
In this part of the process, embeddings are classified  using machine learning models to be identified as one of the criminals. Before applying a classification, model vector normalization is applied so values are scaled. The  scikit  learn normalization library is used for this  purpose. Next,  the names of the criminals are converted from string to integer format. This is done using LabelEncoder of scikit learn. The classification model used is Linear  Support  Vector Machine as it is effective for differentiating between the face embeddings. The linear SVM model is fit on the training data.

D. Plotting Faces
To visualize the working of this entire model a face from the compressed test set is picked. Then embeddings for this image are created. This face embedding is  used as input to  fit in the model and get predictions.

