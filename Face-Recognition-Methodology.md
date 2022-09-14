# # # FACE RECOGNITION OVERVIEW
Face Recognition in simple words means identifying and recognizing an individual on the basis of pictures of their face. Face Recognition is a broader term which basically involves two tasks-
l) Face Verification: To verify if the person is the same as the one in the given dataset.
2) Face Identification: To identify who the person is.

The process of face recognition is divided into four parts-

A. Face Detection
The task of detecting faces from an image, surrounding it using bounding boxes and cropping out unnecessary parts of the image. The detection process is the foundation for further tasks as a face cannot be identified before it is recognised in  a picture. An image may contain more than one face. This step is achieved using various object detection techniques. The main task of these models is to find the position of the face and the coordinates of the extent of face. Then a bounding box is made using this information. The face detection models can be divided into two categories-
l) Feature-Based Detection using filter matching technique.
2) Image-Based using Neural Networks

B. Face Alignment
The detected faces need to be normalised with images present in the database for consistency. Certain models require images to be a particular size, colour, channel etc hence images need to be aligned in that order.

C. Face Extraction
Extracting features from face to make feature vectors. To perform matches the most significant features of a face needs to be converted to vectors. Feature extraction makes data manageable and reduces dimensionality.

D. Face Recognition
The final task of matching the given face with faces from the database and providing results.



















