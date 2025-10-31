## Application Overview

The application interface is divided into three main parts, each serving a distinct purpose for monitoring, configuring, and visualizing the system.
### 1. Information Panel
This section shows key information about the data the app is receiving and sending out.

<img width="512" height="521" alt="image" src="https://github.com/user-attachments/assets/04e49ec5-12a3-4c86-8278-129680c4dbda" />

From top to bottom and left to right the values are the following
* Movement data
   * The amount your avatar should be moving from left to right. These values are between 1 and -1.
   * The amount your avatar should be moving forward or backwards. These values are between 1 and -1.
   * The amount your avatar should be turning from left to right. These values are between 1 and -1.
   * If your avatar should be running or walking. These values are either True or False.

* Distance data
   * These show the distance from the pointer to the 4 colliders around the avatar. These values are between 1 and 0.

* Counter data
   * The amount of hours the leash has been pulled.
   * The amount of minutes the leash has been pulled.
   * The amount of seconds the leash has been pulled.

* Left over data
   * If the leash is currently grabbed. This value is either True or False.
   * The angle of the leash. These values are between 0 and 1.
   * The amount the leash is being pulled or stretched. These values are between 0 and 1.

### 2. Settings Panel

This sections allows the user to control the thresholds and behavior of the leash. 

<img width="506" height="818" alt="image" src="https://github.com/user-attachments/assets/f4f203f6-90e7-40dd-9995-1401c1f17fe8" />

* Temporarily enable and disable section
   * Temporarily Disable or re-enable the leash feature. This is not meant as a permanent solution for toggling on or off the feature. This should be done in the settings top left.
   * Temporarily disable or re-enable to counter feature. This is not meant as a permanent solution for toggling on or off the feature. This should be done in the settings top left.
* Threshold settings
   * Counter Threshold: This is the amount of pull in percentage someone needs to pull the leash in order for the counter to start counting. This value should be kept between 1% and 99%.
   * Running Upper Threshold: This is the amount of pull in percentage someone needs to pull the leash in order for your avatar to start running.
   * Running Lower Threshold: This is the amount of pull in percentage someone needs to pull the leash in order for your avatar to stop running again after starting to run. This is done to prevent your avatar from rapidly switching between running and walking animations.
   * Stretch Threshold: This is the amount of pull in percentage someone needs to pull the leash in order for your avatar to start moving.
   * Turning Threshold: This is the amount of pull in percentage someone needs to pull the leash in order for your avatar to start turning.
   * Turning Goal: This is the amount of distance to the front collider would like to have by turning. The lower how quicker the avatar stops turning near the front.
   * Turning Multiplier: This is the multiplier for the turning. This allows your avatar to turn faster or slower.
   * Zoom: This slider controls the zoom of the Graphic Visualizer.
   * Emergency Stop button: This button can be used when the leash is stuck moving or when you quickly want to stop the system. This turns of both the temporary toggles for the leash and counter and sending zeroed out movement to stop moving. The system can be enabled again by turning on the temporary toggles.

### 3. Graphical Visualizer

The central area providers a real time visual representation of the position, ranges and thresholds for the leash. There's also a scale for the amount of leash pull with mapped thresholds and a legend in the top right.

<img width="3409" height="2086" alt="image" src="https://github.com/user-attachments/assets/0fa21cf7-9c32-4942-8a30-9494002e83eb" />
