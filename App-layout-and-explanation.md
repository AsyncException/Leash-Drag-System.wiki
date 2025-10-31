## Application Overview

The application interface is divided into three main parts, with 3 seperate pages. 

* Information
* Configuration
* Settings

### 1. Information Panel
This is the default page that comes up when the app starts. The sidepanel shows key information about the data the app is receiving and sending out.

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

The right side of the page is reserved for the [Graphical Visualizer](https://github.com/AsyncException/Leash-Drag-System/wiki/App-layout-and-explanation#3-graphical-visualizer)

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

The right side of the page is reserved for the [Graphical Visualizer](https://github.com/AsyncException/Leash-Drag-System/wiki/App-layout-and-explanation#3-graphical-visualizer)

### 3. Graphical Visualizer

The central area providers a real time visual representation of the position, ranges and thresholds for the leash. There's also a scale for the amount of leash pull with mapped thresholds and a legend in the top right.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0fa21cf7-9c32-4942-8a30-9494002e83eb" />

### 4. Settings

The settings contain global application wide settings.

<img width="580" height="528" alt="image" src="https://github.com/user-attachments/assets/f63c5f3a-1623-449e-910e-8cdbd531c76d" />

Settings explanation:
* Enable leash feature: A global toggle to fully disable the leash system. This can be unchecked if you wish to only use the counter feature.
* Enable counter feature: A global toggle to fully disable the counter feature. This should be enabled if you do not intend to use the counter feature for your leash.
* Allow leash toggle: From time to time the colliders that interact with the leash can be bugged and report 0 values, for example when resizing your avatar. This toggle allows the app to try to detect this issue and allow to disable and re-enable the leash. In 99% of the cases this will fix the issues. Side note with this feature it becomes impossible to toggle the leash off without first disabling the leash in threshold/configuration panel (There is a feature request open to solve this).
* Calculation Type: There's a couple different ways to calculate how the leash dragging should behave. Here you can change this in case your current one doesn't work correctly
   * Location: This calculator purely works on where the leash endpoint is located to calculate how fast your avatar moves. If the colliders arent the exact correct size your avatar will never move at the maximum speed possible. This calculator is very good at small and slow movements.
   * Stretch: This calculator uses the amount of stretch the leash bone has to decide the speed of your avatars movement. 100% stretch will cause your avatar to move as fast as possible. This works well for moving large distances but can cause very fast and unpredictable movements for gentle pulls.
   * Combined: Tries to be the best of both worlds. In normal usage this will act the same as the location calculator till the leash gets fully pulled. It then switches over to the stretch calculator. This allows for the small gentle movements from the location calculator while also having the benefit from the speed the stretch calculator provides when someone runs away from your avatar.

### 5. Navigations and other buttons
The navigation exists of 2 main parts. The pages and the footer buttons.

<img width="248" height="161" alt="image" src="https://github.com/user-attachments/assets/9fd93c89-9850-48c7-8278-916e2672c1a1" />

* The Information panel (Eye Icon): Brings the user to the panel explained in [Information panel](https://github.com/AsyncException/Leash-Drag-System/wiki/App-layout-and-explanation#1-information-panel)
* The Threshold/Configuration panel (wrench icon): Brings the user to the panel explained in [Configuration panel](https://github.com/AsyncException/Leash-Drag-System/wiki/App-layout-and-explanation#2-settings-panel)

<img width="65" height="218" alt="image" src="https://github.com/user-attachments/assets/d994bb17-0e52-4151-91ad-f445c7541c9c" />

* Connection state (wifi icon): This shows the current connection state to VRChat. If red it means the app has not found a VRChat client with OSC enabled. Once green the app should be correctly connected to VRChat.
* Unity mode (Unity icon): Puts the app in debug/Unity mode. This allows for debugging of your leash in Unity when using [Av3Emulator](https://github.com/lyuma/Av3Emulator) once OSC is enabled in the settings. Clicking this button again will disable Unity mode and allows the pap to connect to the normal VRChat client again. Its not recommended to have both Unity and VRChat open at the same time to test functionality since they can conflict with ports.
* Debug console (Wrench and Screwdriver icon): Opens a new page with logs for the application. Errors that occur while running the app will show up here.
* Settings (Gear icon): Opens the app settings explained in [Settings](https://github.com/AsyncException/Leash-Drag-System/wiki/App-layout-and-explanation#4-settings)