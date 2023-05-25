# Sitting/Standing
Part of what made this particular problem difficult was differentiating between sitting and standing. From the model's perspective, dynamic movements were easy to distinguish, as they understandably created different acceleration thresholds, but stationary positions were more of a challenge. 

We needed to find a way to use the accelerometer data to tell sitting and standing apart. Looking at this logically, the only position in the body that meaningfully changes is the thigh (standing is upright, sitting is flat). This is what informed our decision to mount the Thingy:52 on the thigh. 

Additionally, our plan to only use the resultant magnitude of accelerometer values was not equipped for this, as it lost all sense of direction. Hence, the inclusion of the Z-axis acceleration as an additional ML model feature was necessary.

# Configuring Accelerometer/Gyroscope
_insert your complaints here_