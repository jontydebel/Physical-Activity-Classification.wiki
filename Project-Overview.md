# Project and Scenario Description
what is the project
Sitting
Standing
Walking - Slow/Normal/Fast
Jogging/Running
Jump-Rope


# Key Performance Indicators
1. ML Model is able to detect all different classifications with a >85% (17 in 20 readings are correct) accuracy rating.
   * Model will predict current physical activity to be correct or within the immediate neighbour classifications. (i.e. Fast-walking being neighbour of Jogging)
2. Data and physical state to be displayed on web dashboard
   * Current physical state to be displayed on web dashboard in close to real time (~2s update time)
   * Web-dashboard should be simple and practical, with all key information clearly displayed.
3. Physical mounting
   * Device can be securely attached to the body and does not interfere with movement or have any issues with connection during rigorous activity.
4. Seamless starting
   * Thingy:52 should begin to work as soon as it is switched on.
   * nRF52840 Dongle should begin to work as soon as it is plugged in and the python script is running.
   * Bluetooth connection between Thingy:52 and nRF52840 should re-connect seamlessly and allow for powering cycling of either device.
5. Static and ... ML model
   * ML Model in Python Script should be static and able to run without needing to be retrained every run instance.
   * ML Model should be applicable to any person who has the device attached, with a high accuracy (>85%) for all cases.

# System Overview
 (Hardware Architecture - block diagram of system, Top-level flow
chart of software implementation (mote and PC).
![blockdiagram](https://github.com/jontydebel/Yggdrasil-Blue/blob/main/csse4011_project.png?raw=true)


# Sensor Integration
The Thingy52's MPU9250 Sensor (More specifically, the MPU6050 sub-module) is being used to record the 3-axis accelerometer and gyroscope data. These sensors were decided upon as they will have the most correlation to changes in physical state. Sensor data is passed over BT to the dongle, before being processed. The processed sensor data will be the average value and standard deviation of all 3 axis for both the accelerometer and gyroscope. This average and standard deviation will be calculated using a sliding window of 2 seconds, allowing the data to be representative of your current state of movement. This processed data will be input into the ML model to predict the state of physical activity. Finally, this state is then pushed to the web dashboard to be displayed for the user.

What sensors are used? What type of data is required? How are
the sensors integrated?
# Wireless Network Communication or IoT protocols/Web dashboards
What is the
network topology or IoT protocols used? What protocols are used and how? What is
sort of data rate is required? Should also include a message protocol diagram.
# Algorithms schemes used
For each ML model tested, the provided inputs will be computed as aggregated values from the data within the sliding window. These will be both the mean and standard deviation of the resulting vector created by the X,Y,Z axes from both accelerometer and gyroscope readings. Ultimately this means there will be 4 inputs:
  * Accelerometer Standard Deviation
  * Accelerometer Mean
  * Gyroscope Standard Deviation
  * Gyroscope Mean

We tested the following ML algorithms using preliminary data to classify the different movement types and achieved the following levels of accuracy for a 2-second window:
  * K-Nearest-Neighbour Classifier - 91%
  * Support Vector Machine (SVM) - 80%
  * Convolutional Neural Network - 79%
  * Naive Bayes - 63%

In addition, we varied the length of the sliding window, attempting to minimise latency and maximise accuracy, settling on 1.5 seconds as the most optimal window length. 
Note that this training is relatively inextensive compared to future data collections, and as such only serves as an approximate representation of each model in this use case.