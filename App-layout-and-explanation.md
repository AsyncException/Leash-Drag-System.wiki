## Application Overview

The application interface is divided into three main parts, each serving a distinct purpose for monitoring, configuring, and visualizing the system.
### 1. Information Panel
This section shows key information about the data the app is receiving and sending out.

<img width="396" height="471" alt="476137002-788aa740-4a7d-418c-ad3e-c0c8fe620482" src="https://github.com/user-attachments/assets/5df4a50f-1cd9-4c60-b158-fd4bfc2ffbd2" />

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

<img width="405" height="843" alt="476136527-81d075f6-459a-4545-8903-ad670205e70b" src="https://github.com/user-attachments/assets/5c5b8d70-ffc7-4f1f-ac9a-3281f81dba70" />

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

<img width="1000" style="aspect-ratio: 2/1" alt="476139373-a7119536-df5d-4aaa-91ed-35b20ab2ec35" src="https://github.com/user-attachments/assets/dfeade24-0bd6-42fa-aff4-c39aa4fd7565" />
