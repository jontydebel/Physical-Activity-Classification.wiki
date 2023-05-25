# Project Description
The aim of this project is to develop a Machine Learning (ML) Model that is able classify a persons current physical state. The data being used for this ML model will be provided by a Thingy:52 that will strapped to the person's body. This Thingy:52 will retrieve values of two sensors, an accelerometer and gyroscope, that will be used to predict the physical state of the person. There are 8 categories that will be considered in this model:
1. Sitting
2. Standing
3. Walking - Slow
4. Walking - Normal
5. Walking - Fast
6. Jogging
7. Running
8. Jump-rope (Consistent jumping over at least a 2s window)

By the end of this project, it is hoped that all 8 of these physical states will be able to be predicted with an accuracy of greater than 85%. Multiple different models will be trained and tested during this project to ensure the most accurate classification is able to be achieved.

# Key Performance Indicators
1. ML Model is able to detect all different classifications with a >85% (17 in 20 readings are correct) accuracy rating.
   * Model will predict current physical activity to be correct or within the immediate neighbour classifications. (i.e. Fast-walking being neighbour of Jogging)
2. Data and physical state to be displayed on web dashboard in close-to-real time
   * Current physical state to be displayed on web dashboard in close to real time (~2s update time)
   * Web-dashboard should be simple and practical, with all key information clearly displayed.
3. Physical mounting
   * Device can be securely attached to the body and does not interfere with movement or have any issues with connection during rigorous activity.
4. Seamless _'starting'_ - ease of use
   * Thingy:52 should begin to work as soon as it is switched on.
   * nRF52840 Dongle should begin to work as soon as it is plugged in and the python script is running.
   * Bluetooth connection between Thingy:52 and nRF52840 should re-connect seamlessly and allow for powering cycling of either device.
5. Static and reliable ML model
   * ML Model in Python Script should be static and able to run without needing to be retrained every run instance.
   * ML Model should be trained to be applicable to any person who has the device attached (flexible model), with the same high accuracy (>85%) for all cases.

# System Overview
![systemarchitecture](https://github.com/jontydebel/Yggdrasil-Blue/blob/main/System%20Block%20Diagram.png?raw=true)
![blockdiagram](https://github.com/jontydebel/Yggdrasil-Blue/blob/main/csse4011_project.png?raw=true)


# Sensor Integration
The Thingy:52's MPU9250 Sensor, more specifically, the MPU6050 sub-module, is being used to record the 3-axis accelerometer and gyroscope data. These sensors were decided upon as they will have the most correlation to changes in physical state. To enable these sensors on the Thingy:52, it is required for power to the sensor be enabled, by setting the Thingy:52's SX1509 IO Pin 8. Sensor data is passed over BT to the dongle, before being processed. The processed sensor data will be the average value and standard deviation of all 3 axis for both the accelerometer and gyroscope. This average and standard deviation will be calculated using a sliding window of 2 seconds, allowing the data to be representative of your current state of movement. This processed data will be input into the ML model to predict the state of physical activity. Finally, this state and accompanying data is then pushed to the web dashboard to be displayed for the user.


# Wireless Network Communication or IoT protocols/Web dashboards
## Message Protocol Diagram
![Message Protocol](https://github.com/jontydebel/Yggdrasil-Blue/blob/main/Message%20Protocol%20Sequence.png)
## Bluetooth Communications
This project uses a Bluetooth connection to pass sensor information from the Thingy:52 to the nRF52840. The network initialises the nRF52840 as the central role and the Thingy:52 as a peripheral. The Thingy:52 performs connectable advertising for the nRF52840 to connect. Once the nRF52840 connects, an MTU exchange occurs to change the maximum MTU length from its default of 23 to a value of 65, allowing all 6 sensor readings (3-axis accelerometer and gyroscope) to be transmitted in one transmission. Following this, the Thingy:52 repeatedly sends the sensor readings to the nRF52840 to be processed. The data rate of the transmissions sent from the Thingy:52 will be at a rate of ~20Hz to allow for approximately 40 samples for each 2-second window that is being analysed.

## Tago.io Web Dashboard - RESTful API
Link to dashboard: https://6438d9e4ed48a70009ce2607.tago.run/dashboards/info/646b685e2e95060009633db3?anonymousToken=00000000-6438-d9e4-ed48-a70009ce2607

Web dashboard communication is implemented using the RESTful API. The python code will receive the sensor readings from the nRF52840 and, once the data has been processed and applied to the ML model, the python code will then convert the physical state into an applicable JSON format, before sending it via a HTTP POST request to the web dashboard being used (Tago.io). Tago.io stores incoming data into data 'buckets', which store historical values of a given variable and automatically assign each a timestamp watermark upon arrival. This allows us to view historical data within any interval of our choosing. For the physical activity state this will only need to be the most recent value, but we may choose to display multiple points of previous accelerometer/gyro data.

Worker threads will be spawned every time a new POST request needs to be sent to the dashboard. This is to minimise interruption on the main thread, as even a short pause can be detrimental with a ~30 Hz sampling rate.

> **"They were bred for slavery and died with their purpose fulfilled."**

_-The Restful Threadism Manifesto by Jordan Lim_

# Algorithms schemes used
For each ML model tested, the provided inputs will be computed as aggregated values from the data within the sliding window. A vector will be created from the X,Y,Z readings from both accelerometer and gyroscope readings will then have their mean and standard deviation calculated. Ultimately this means there will be 4 inputs:

  * Accelerometer Vector Standard Deviation
  * Accelerometer Vector Mean
  * Gyroscope Vector Standard Deviation
  * Gyroscope Vector Mean

Using preliminary data, we have tested the following ML algorithms to classify the different movement types and have narrowed our ML algorithm selection to following 4 models, as these showed the best results from preliminary testing.
  * K-Nearest-Neighbour Classifier
  * Support Vector Machine (SVM)
  * Convolutional Neural Network
  * Naive Bayes

In addition, we intend on varying the length of the sliding window between 1-4 sec in an attempt to find an optimal balance between latency and accuracy.
Note that this training is relatively inextensive compared to future data collections, and as such only serves as an approximate representation of each model in this use case.