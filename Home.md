# Project Wiki: Smart Traffic Light System
## Introduction
The Smart Traffic Light System project aims to enhance traffic management at intersections using computer vision and artificial intelligence. Here’s a summary of my progress so far:

## Week 1: Research on Traffic Detection Methods

Explored two primary methods for traffic detection:

Thermal Cameras:

Pros:

* Accuracy: Thermal cameras can detect vehicles even in low visibility conditions (e.g., fog, darkness).
* Non-Intrusive: They don’t rely on physical sensors embedded in the road.

Cons:

* Cost: Thermal cameras can be expensive to install and maintain.
* Limited Object Information: They may not provide detailed information about vehicle types or speeds.

Normal Cameras:

Pros:

* Cost-Effective: Normal cameras are widely available and affordable.
* High Resolution: They can capture detailed images and video.

Cons:

* Visibility Challenges: Normal cameras may struggle in adverse weather conditions (e.g., rain, glare).
* Dependency on Lighting: Proper lighting is crucial for accurate detection.

## Week 2: AI Object Detection Algorithms

Researched various AI algorithms for object detection.
Focused on YOLO (You Only Look Once):
YOLO is a real-time object detection system that divides the image into a grid and predicts bounding boxes and class probabilities for each grid cell.
Experimented with YOLO using sample video.

## Week 3: Vehicle Tracking and Counting

Developed a program to track vehicles within a virtual boundary:
Used YOLO for initial detection.
Implemented vehicle tracking using techniques like Kalman filters or centroid tracking.
Successfully counted vehicles passing through the defined area.

## Week 4: Simulating an Actual Junction

Extended the program to simulate a real-world junction:
Modeled the behavior of multiple lanes and traffic flow.
Prepared the groundwork for implementing traffic light control algorithms.

## Next Steps

Work on modeling and optimizing traffic light control algorithms.
Explore adaptive timing strategies based on real-time traffic data.