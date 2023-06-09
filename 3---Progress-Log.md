## 08/05/2023
* GitHub Repository and Wiki Set-up
* Thingy52 sensors have been set-up and are printing accelerometer and gyroscope readings. Has been pushed as temporary folder at this stage.
  * Thingy52 sensor requires editing of the Thingy52 board.c file to enable the correct pins to enable power to the M9250 Sensor.
  * Additionally, an overlay.dts file is required to initialise the sensors as well.

TODO: 
* Combine sensor data with bluetooth and test.

* Thingy52 now works with bluetooth and sensor threads at same time. Sending to be tested.

## 09/05/2023
* BT tested. Currently can only send a maximum of 3 sensors readings (3 floats) due to default BT message length of 23 Bytes. BT configuration to be a larger size currently in progress.
* Python data logging code for model training now set-up and working. Currently only tested with 3 of the 6 sensor readings.
* Created a harness for Thingy52, allowing it to be strapped to leg to receive more consistent readings during physical activity.

## 10/05/2023
* Added mtu exchange protocol to increase the max MTU size from 23 to 65. Expanded the BT message struct to include the gyroscope data as well. Sending has been tested and now transmits both sensor readings to dongle at a rate of ~20Hz
* Collect preliminary training data. Tested training data on various ML models
## 11/05/2023
* Diagrams for wiki created. All empty wiki content filled out.
## 12/05/2023
* Additional training data collected
## 16/05/2023
* Implemented data ingestion and aggregation for mean and standard deviation within sliding window of 60 samples (approx. 2 sec)
* Tested multiple classification algorithms, currently KNN model is the most accurate at 98% accuracy with initial batch testing. More complex models (MLP's with optimised hyperparameters etc.) reached very similar accuracies but KNN decided upon due to reduced complexity.
## 23/05/2023
* Implemented live movement prediction with ~1 second latency
* Added Z-axis for sit/stand differentiation for the ML model
* Created Tago.io dashboard and implemented RESTful API commmunication from Python Script
* Tested full set-up with Tago.io dashboard. Works seamlessly with accurate readings (~1-2s update rate on Tago)
## 24/05/2023
* Recorded show-case videos
* Added more information to wiki
* Took team photo