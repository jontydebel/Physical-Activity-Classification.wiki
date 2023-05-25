# Sitting/Standing
Part of what made this particular problem difficult was differentiating between sitting and standing. From the model's perspective, dynamic movements were easy to distinguish, as they understandably created different acceleration thresholds, but stationary positions were more of a challenge. 

We needed to find a way to use the accelerometer data to tell sitting and standing apart. Looking at this logically, the only position in the body that meaningfully changes is the thigh (standing is upright, sitting is flat). This is what informed our decision to mount the Thingy:52 on the thigh. 

Additionally, our plan to only use the resultant magnitude of accelerometer values was not equipped for this, as it lost all sense of direction. Hence, the inclusion of the Z-axis acceleration as an additional ML model feature was necessary.

# Configuring Accelerometer/Gyroscope
A large issue found with configuring the sensors used on the Thingy:52 is that the Zephyr Thingy:52 library did not contain any configuration for the MPU9250 module, which contains the accelerometer and gyroscope sensors. 

Power to this sensor was disabled by default, this meant that changes had to be made to the board.c file to first enable power towards the sensor, and additional modifications had to be made to the power-up cycle. This included changing the default pin define from 10 (which was incorrect) to 8, as well as adding a longer wait, as the MPU9250 required more than the default 1ms to set its ID to the correct label; the same as its predecessor the MPU6050, which zephyr was configured for. 

After these changes were made, an overlay file also had to be created to allow for the MPU9250 to be recognized by Zephyr, an issue which was present due to the Zephyr Thingy:52 libraries also not containing any reference at all to the MPU9250. Once these changes were made to the board.c file, and the overlay file was added, the sensors were then able to activated correctly and our required data could be collected.