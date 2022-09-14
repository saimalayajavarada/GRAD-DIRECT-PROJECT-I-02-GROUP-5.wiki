## <ins>GRAD-DIRECT-PROJECT-I-02-GROUP-5</ins>
> A project for demonstrating team collaboration. 

#### Teammates - 05
   * Jessica Merugu- Developer   
   * Sai Malayaja Varada -Quality assurance tester
   * Shaik Zabheen- Web application developer     
   * Bhavishya Yarapathineni- Cloud developer  
   * Prasanna konakanchi- Android application developer   

### <ins> Face Detection And Recognition Using Criminal Identification 👀👮‍♀️ </ins>

<img align="center" alt="coding" width="400" src="https://st3.depositphotos.com/2924751/16089/i/950/depositphotos_160897662-stock-photo-face-detection-and-recognition-of.jpg">

This article is about face detection for criminal detection. For face recognition systems, see [Facial recognition system](https://en.wikipedia.org/wiki/Facial_recognition_system). For human face perception, see [Face perception](https://en.wikipedia.org/wiki/Face_perception).

Face detection is a computer technique that recognizes human faces in digital images and is utilized in many different applications. The psychological procedure through which people find and focus on faces in a visual context is known as face detection.

<img align="right" alt="coding" width="220"  height="200" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Face_detection.jpg/220px-Face_detection.jpg">

##### <ins> Definition and related algorithms </ins>

Face detection can be regarded as a specific case of [object-class detection](https://en.wikipedia.org/wiki/Object-class_detection). In object-class detection, the task is to find the locations and sizes of all objects in an image that belongs to a given class. Examples include upper torsos, pedestrians, and cars. Face detection simply answers two questions, 1. are there any human faces in the collected images or video? 2. where is the location?

Face-detection algorithms focus on the detection of frontal human faces. It is analogous to image detection in which the image of a person is matched bit by bit. The image matches the image stored in a database. Any facial feature changes in the database will invalidate the matching process.

A reliable face-detection approach based on the [genetic algorithm](https://en.wikipedia.org/wiki/Genetic_algorithm) and the [eigen-face](https://en.wikipedia.org/wiki/Eigenface) technique:

Firstly, the possible human eye regions are detected by testing all the valley regions in the gray-level image. Then the genetic algorithm is used to generate all the possible face regions which include the eyebrows, the iris, the nostril, and the mouth corners.

Each possible face candidate is normalized to reduce both the lighting effect, which is caused by uneven illumination; and the shirring effect, which is due to head movement. The fitness value of each candidate is measured based on its projection on the eigenfaces. After a number of iterations, all the face candidates with a high fitness value are selected for further verification. At this stage, the face symmetry is measured and the existence of the different facial features is verified for each face candidate.

                              