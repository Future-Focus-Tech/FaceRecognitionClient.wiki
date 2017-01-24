Welcome to the FaceRecognitionClient wiki!

#About
This repository is *client-site* part of Face Recognition.

Here, when triggered, we will be collecting frames from *camera* and do
face detection on those frames.

If we have any faces in that frames, we will crop those faces. And find
the face with high area to make sure that we are actually considering
the person exctly infront of the camera.

Using the above procedure, we collect a configurable yet more than
minimum number of faces required and send those to server side. We we
are requesting the server to train for face, we also need to send an
integer for each face as an identifier &mdash; because that is how
OpenCV's FaceRecoginition works. If we are requesting the server to
recognize the faces, it is sufficient to send only images to the server.


For detecting faces in those frames read, we are using Haar Cascades.

##Technologies
- tracking.js
- face.js

To track the faces on a frame.


#Usage
This is front-end code. And this can be included and used as long as you
have the server-side part of this application is loaded into a OpenMRS
and serving. As OpenMRS is electronic medical record system and we wrote
the server part of it as a OpenMRS module. 

It will be useful for any projects related health.
