# Object Recognition
Object recognition is a general term to describe a collection of related computer vision tasks that involve identifying objects in digital photographs.

* Image classification involves predicting the class of one object in an image
* Object localization refers to identifying the location of one or more objects in an image and drawing abounding box around their extent
* Object detection combines these two tasks and localizes and classifies one or more objects in an image.

## 1. Image Classification: 
Predict the type or class of an object in an image.
### Input: 
An image with a single object, such as a photograph.
### Output: 
A class label (e.g. one or more integers that are mapped to class labels).

## 2. Object Localization: 
Locate the presence of objects in an image and indicate their location with a bounding box.

### Input: 
An image with one or more objects, such as a photograph.
### Output: 
One or more bounding boxes (e.g. defined by a point, width, and height).

## 3. Object Detection: 
Locate the presence of objects with a bounding box and types or classes of the located objects in an image.

### Input: 
An image with one or more objects, such as a photograph.
### Output: 
One or more bounding boxes (e.g. defined by a point, width, and height), and a class label for each bounding box.


## Reference

* A Gentle Introduction to Object Recognition With Deep Learning. https://machinelearningmastery.com/object-recognition-with-deep-learning/
