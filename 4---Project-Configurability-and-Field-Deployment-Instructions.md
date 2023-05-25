# Project Configurability
Outline of steps taken to ensure that the project firmware and hardware can be (re) configured for additional features.
To ensure that the projects firmware and hardware can be configured for additional features the following measures have been taken:
* To add additional classifications to the model, both data-logging and ML model training code has been supplied. 
  * Simply run the logger to retrieve the training data for the additional classifications, before adding your classification to the ML model training code. Then run the aforementioned training code to create a new model.
  * The training code will also print out a k-value accuracy test (using a range of k-values) to allow for fine-tuning of accuracy for the new model.
* Thingy:52 and nRF bluetooth is set-up as a mesh network, allowing for additional sensors to be attached. NOTE: This will require the aforementioned re-training of the data to accommodate for the additional sensor values.
* The data formatting and training process is in a factory-line like structure. This is to streamline the model retraining process in the event that a different sensor or mounted device needs to be used. The steps are as follows:
   1. With the nRF dongle already programmed to send colon delimited values over serial, plug the dongle in to the machine.
   2. Navigate to the `dv` folder in the repository.
   3. Open the `0_data_logger.py` script and change your destination filename to be of the naming scheme `[movement]_[subtype]_[trialnumber].csv`, for example `running_1.csv` or `walking_slow_3.csv`. Run the script.
   4. Ensure the `data` folder is populated with your raw movement data.
   5. Run the `1_clean_consolidate.py` script. This script combines, vectorises, aggregates and transforms all raw data into the file `_PROCESSED.csv`.
   6. Run the `data_training.py` script. This should create a KNN model serialised to a file called `Model_KNN.obj`.
   7. Any future runs of `tago_comms.py` will now use this new `Mode_KNN.obj` file as the classification model.

# Deployment Instructions and Video
[Video of Field Deployment](https://www.youtube.com/watch?v=_bnCCL6Dhuk)

To successfully deploy this project, the following instructions must be adhered to for each device.

## Thingy:52
1. With-in the zephyr board.c file for the Thingy:52 (Located in zephyr/boards/arm/thingy52.../board.c), set the define for the VON pin from 10 to 8. GET FULL PATH AND DEFINE NAME
2. Install J-Link SDK (PASTE LINK TO IT HERE)
3. OPTIONAL: If wanting to add additional Thingy:52 sensors, change the BT ID within the oslib files before building. (And add to nRF connection list)
3. Go to AHU (RENAME THIS IN GIT) directory and run `west build -p`
4. Following the build, flash your Thingy:52 using `west flash -r jlink`
5. Securely strap device to your leg.
6. Power-on Thingy:52 when rest of devices are ready for use.

## nRF Dongle (nRF52840)
1. In your linux environment, install the nrfutil software with the command `pip3 install nrfutil`.
2. Run the command `sudo usermod -a -G dialout $USER`. This is to ensure that the TTY permissions necessary to load the binary using `nrfutil` are assigned to the current user.
3. Navigate to the 'bsu' folder in the repository and run `west build -p always` followed by `./make`. The `./make` command executes a pre-written script that build the binary through nrfutil and flashes it to the dongle.
4. Press the bootloader button on the nRF dongle so that the LED is flashing red (fading). The dongle should now be flashed with the required code.
5. Plug into PC that is running the python script.

## PC
_Note: This method assumes that no retraining of the ML model is required. If required, refer to the _configurability_ section above_
1. In your chosen environment, ensure that you have a Python interpreter installed with the following packages using a package manager of your choice (e.g. pip):

   * scikit-learn
   * pandas
   * NumPy
   * pyserial
   * requests
   * strip_ansi
   * json
   * pickle

2. Navigate to the `dv` folder in the repository.
3. Run the python script named `tago_comms.py` ensure this is run in-place, as the script has dependencies located in its current directories.
4. Ensure that the now flashed nRF dongle is plugged in to the PC and the Thingy:52 is switched on. The running python script should start indicating in the terminal that data is being received and processed.
5. Open the tago.io dashboard with the following link: https://6438d9e4ed48a70009ce2607.tago.run/dashboards/info/646b685e2e95060009633db3?anonymousToken=00000000-6438-d9e4-ed48-a70009ce2607
6. The current movement state should now be displaying in real-time.
