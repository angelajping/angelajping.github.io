---
layout: project
title: "Automated Vehicle Sensor Fusion"
category: summer
order: 1
org: "Systems Optimization Laboratory at National Taiwan University"
dates: "Summer 2026"
role: "Researcher"
tools: "Python, ROS 2, CAD"
summary: "Developing a ROS 2 perception pipeline integrating stereo vision and LiDAR through late fusion for real-time detection of vehicles and pedestrians in different lighting conditions"
cover: /images/sensorfusioncover.JPG
images:
  - src: /images/sensorfusioncover.JPG
    alt: "Sensor Fusion Setup"
    caption: "Sensor Fusion Setup"
  - src: /images/sensordark.JPG
    alt: "Sensor Testing in the Dark"
    caption: "Sensor Testing in the Dark"
# Example once you have photos (put files in /images):
# images:
#   - src: /images/summer-research-1.jpg
#     alt: "Describe the image"
#     caption: "Caption"
links:
  - label: "Fusion Node Code on GitHub"
    url: "https://github.com/angelajping/zed_lidar_fusion"
# Example:
# links:
#   - label: "Code on GitHub"
#     url: "https://github.com/angelajping/REPO-NAME"
---
## Goal

Take an established object detection program with a Zed2i stereo camera and add a C16 LiDAR sensor to improve depth perception and the system’s object detection in darker environments.

## What I did

* Created a mounting system through CAD and 3D printed it with a design that allowed it be attached to aluminum frames. This kept the sensors at a constant distance away from each other, making fusion more simple.
* Used ROS 2 and Python for writing a fusion node that automatically translates the coordinate systems, synchronizes the data, and compares sensor data points
* Tested the system in various different lighting environments of 10, 25, 180, 350, 470, 500, and 665 lux.
* Compared depth measurements of Zed2i and LiDAR at distances starting from 1.5m to 4.0m, incrementing by 0.5m each time.
* Looked at the Zed2i’s confidence rating compared to distance and lighting. Then, averaged object distance error

## Result

* Zed2i’s object detection confidence rating drastically decreased in darker environments as well as at 3 and 4 meters.

* Zed2i object detection average percent error changed depending on light conditions

* LiDAR’s average percent error stayed consistent throughout all conditions
