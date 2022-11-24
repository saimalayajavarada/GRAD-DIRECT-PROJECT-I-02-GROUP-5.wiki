### HOG Algorithm

* HOG stands for Histogram of Oriented Gradients. Distribution of intensity gradients will define the appearance and shape of objects. This hog is a feature descriptors used for processing, simplifying the image. It has two phases.
### Steps Followed
* In PyCharm, we created a python file named Face_detection.py
* Open the command prompt and install the given packages - dlib, numpy, pillow.  Also libraries - face_recognition, openvc python(pip install opencv python == 4.4.0.40)
### Importing dlib 
![image](https://user-images.githubusercontent.com/98067220/203713176-4a655813-a652-4777-a6ab-988d4ceb68e1.png)
### Importing Face_recognition, pillow, numpy 
![image](https://user-images.githubusercontent.com/98067220/203713654-4ea862f7-a525-46c9-900a-8804d9e9f63f.png)
### Importing Open cv python 
![image](https://user-images.githubusercontent.com/98067220/203713772-52f03f75-166d-4a9c-b796-ae3786ca39d8.png)
* Downloaded any image from Google and renamed the file name as "test1" and saved. Uploaded the image under CIS folder.(test1.jpg)
* **Phase 1 :** Run the Face_Detection.py file , Face detection is done by cv2(open cv) and face_recognition libraries which we have imported. The face will be detected in a red square box. 
* Explanation for program:
1. face_detect() is function call
2. cv2.imread() is used to read the image
3. face_recognition - Library used for face recognition. , it calls a function called load_image_file which converts the loaded image into a Face recognition object.
4. face_location() function is used for Feature extraction.It extracts the coordinates from a given image likie top, right, bottom, left. These coordinates are stored with the original image and draw a rectangle around them using cv2's rectangle method with color values ranging from 0 to 255 (black).
### Open cvv python method :
OpenCV-Python is a library of Python bindings designed to solve computer vision problems. cv2.rectangle() method is used to draw a rectangle on any image.
* Syntax: cv2.rectangle(image, start_point, end_point, color, thickness)
* Parameters:
* image: It is the image on which rectangle is to be drawn.
* start_point: It is the starting coordinates of rectangle. The coordinates are represented as tuples of two values i.e. (X coordinate value, Y coordinate value).
* end_point: It is the ending coordinates of rectangle. The coordinates are represented as tuples of two values i.e. (X coordinate value, Y coordinate value).
* color: It is the color of border line of rectangle to be drawn. For BGR, we pass a tuple. eg: (255, 0, 0) for blue color.
* thickness: It is the thickness of the rectangle border line in px. Thickness of -1 px will fill the rectangle shape by the specified color.
* Return Value: It returns an image.

**Phase 2 :** Finally after detecting the face, the captured area of the image is converted into pixels and stored in the x coordinate. The y coordinate will contain the all the details of the person.
### Flowchart On Face Detection
----------------------------------------------------------------
<img width="957" alt="Flow Chat" src="https://user-images.githubusercontent.com/98067220/203716757-a880f44e-d375-4b0d-ad09-8a9a274894d6.png">

### Python Code For Face Detection
---------------------------------------------------------------
![image](https://user-images.githubusercontent.com/98067220/203715775-b677fe01-a587-46be-8ddd-7c8a3d5d2832.png)
### Result Of A Detected Face
---------------------------------------------------------------
<img align="center" alt="coding" width="400" src="https://user-images.githubusercontent.com/98067220/203715958-5c8d7c7e-e53f-46b3-aaf0-0171428a4bc2.png">


