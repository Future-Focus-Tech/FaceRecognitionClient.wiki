Welcome to the FaceRecognitionClient wiki!

#Aim
This project's aim is to provide functionality of face recognition as an [OpenMRS][] module.
Identifying patients using face recognition, to consistently use their medical records,
in [Bahmni][], as a part of digitizing patient information. It will be useful for projects related to health.
For more information about our proof-of-concept, check [Imagining Patient Experiences with Face Recognition, IoT and OCR][].

# Implementation

## [Server-side][]

## Client-side

### About
This repository is *client-site* part of Face Recognition.

When `index.html` is opened, browser will open the system *camera* to collect frames and 
detect faces on those frames. If we find any faces in that frames, we will crop those faces. 
Usually we will have more than one face in a frame. So, *we will consider face with high area, 
to make sure that we are considering the person close to camera*<sup>1</sup>. 


Using the above procedure, we collect a configurable yet more than
minimum number of faces required and send those to server side. If we
are requesting the server to train for face, we also need to send an
integer for each face as an identifier &mdash; because that is how
OpenCV's Face Recognition works. If we are requesting the server to
recognize the faces, it is sufficient to send only images to the server.


For detecting faces in those frames, we are using [Haar Cascades][Face Detection using Haar Cascades].

### Technologies Used
- tracking.js
- face.js

To track the faces on a frame.


###Usage
This is front-end code. And this can be included and used as long as you
have the server-side part of this application is loaded into a OpenMRS
and serving. As OpenMRS is electronic medical record system and we wrote
the server part of it as a OpenMRS module. 





---

<sup>1</sup>
This feature need to be implemented.


[OpenMRS]: http://openmrs.org/
[Bahmni]: www.bahmni.org/

[Imagining Patient Experiences with Face Recognition, IoT and OCR]: https://www.thoughtworks.com/insights/blog/imagining-better-patient-experience-face-recognition-iot-and-ocr
[Server-side]: https://github.com/Future-Focus-Tech/FaceRecognizerOMOD
[Face Detection using Haar Cascades]: http://docs.opencv.org/trunk/d7/d8b/tutorial_py_face_detection.html


