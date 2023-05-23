# Project Configurability
Outline of steps taken to ensure that the project firmware and hardware can be (re) configured for additional features.
To ensure that the projects firmware and hardware can be configured for additional features the following measures have been taken:
* To add additional classifications to the model, both data-logging and ML model training code has been supplied. 
  * Simply run the logger to retrieve the training data for the additional classifications, before adding your classification to the ML model training code. Then run the aforementioned training code to create a new model.
  * The training code will also print out a k-value accuracy test (using a range of k-values) to allow for fine-tuning of accuracy for the new model.
* Thingy:52 and nRF bluetooth is set-up as a mesh network, allowing for additional sensors to be attached. NOTE: This will require the aforementioned re-training of the data to accommodate for the additional sensor values.

# Deployment Instructions
To successfully deploy this project, the following instructions must be adhered to for each device.

## Thingy:52
1. With-in the zephyr board.c file for the Thingy:52 (Located in zephyr/boards/arm/thingy52.../board.c), set the define for the VON pin from 10 to 8. GET FULL PATH AND DEFINE NAME
2. Install J-Link SDK (PASTE LINK TO IT HERE)
3. OPTIONAL: If wanting to add additional Thingy:52 sensors, change the BT ID within the oslib files before building. (And add to nRF connection list)
3. Go to AHU (RENAME THIS IN GIT) directory and run 'west build -p'
4. Following the build, flash your Thingy:52 using 'west flash -r jlink'
5. Securely strap device to your leg.
6. Power-on Thingy:52 when rest of devices are ready for use.

## nRF FULL NAME

## PC