# Avatar Setup

## Unity package contents
The Unity package contains a couple of useful prefabs and content that makes the setup a bit easier. Some of the prefabs contain some Gimbals or Toggles from [VRCFury](https://vrcfury.com/). Its not necessarily required to add [VRCFury](https://vrcfury.com/) to your avatar but it can make the setup easier since you can easily copy over the examples. The following stuff is included in the package:
* LDS Controller prefab: This is the basic controller for the leash.
* LDS Controller + Toggle Example prefab: The same controller as above but also a recommended toggle to enable or disable the Leash system. The toggle could be expanded to toggle your own leash mesh.
* Counter example prefab: An example of how the counter/timer could be setup with the required radial menus for VRCFury.
* Counter texture: An example of a number matrix which you can adjust to show different fonts or other content on the counter.
* Counter material: A material thats setup for the counter.
* Timer shader: This is the shader thats required for the counter to work correctly.

## Prepping your avatar
The system itself doesn't come with a leash you can put on your avatar. You will need to either find a leash or add a leash onto your avatar. After adding a leash to your avatar you will have to setup the following stuff on your leash.

* Add a phys bone to your leash and setup the movement to your liking.
   * Make sure that the phys bone is allowed to be grabbed.
   * We recommend disabling Posing (this could cause your avatar to be stuck walking).
   * Under "Options > Parameter" make sure you enter "Leash" without the quotes as shown in the screenshot below.
<img width="755" height="214" alt="2e91ee68-6e10-4431-864f-5fb1c4800c2a" src="https://github.com/user-attachments/assets/e8b8df03-d9fb-4064-adbd-b354abd1b323" />

## Setting up the Leash system
1. Add either the "LDS Controller" or the "LDS Controller + Toggle example" to your avatar. _If you don't have VRCFury installed there might be a couple of scripts missing. The ones on the LDS Controller can be removed without issue._
2. Make sure to drag the "LDS Controller" game object under your avatar's root.
3. On the "LDS Leash End Pointer" game object, in the "VRC Position Constraint" in source 0 you have to put the end point of your leash. This is the target the Contact Receivers will measure. There should now be a small yellow ball at the end of your leash.
<img width="630" height="853" alt="image" src="https://github.com/user-attachments/assets/f6d94087-7ca9-4921-b9f4-c2823409b2a5" />

4. On the "LDS Contact Receivers" game object, in the "VRC Position Constraint" in source 0 you also have to put the end point of your leash. The Contact receivers should now jump to the height of your leash endpoint.
5. Adding a toggle animation: By default the whole "LDS Controller" should be disabled and only enabled locally. In VRCFury this is easily setup and an example has been added in the prefab or create a toggle yourself by enabling "Seperate Local State" and setting it up as the screenshot below.
<img width="777" height="225" alt="476353967-88aa0499-a2bd-4033-9ebd-fa44516e69c8" src="https://github.com/user-attachments/assets/94e0eb97-3b5d-433c-8872-4d943e588ea5" />

## Setting up Zero input leash Toggle
In a couple of situations the colliders stop sending over the distance (for example changing avatar height). In almost all situations this can be solved by toggling the colliders. The app has an option in the settings to do this automatically. To make use of this feature you need to adjust your toggle to use the parameter name "Leash_Enabled". In VRCFury this can be done by enabling "Use Global Parameter" in the options.
<img width="773" height="457" alt="image" src="https://github.com/user-attachments/assets/c3728e42-1b98-438c-b050-32a28982e7ef" />

## Setting up counter/timer
To add the counter to your collar/leash it is recommended to add a new mesh and material to your collar. The UV of the mesh should take up the whole UV pane in order for the shader to correctly display the counter.

1. Adding the new mesh and setting up the UV like the example below. You can also add a unity Plane and position it correctly on your avatar.
<img width="1554" height="1591" alt="d5882d24-80e1-41e7-91bc-2da82a77ee55" src="https://github.com/user-attachments/assets/77f19e5c-637e-4969-9d3b-f66638d051ec" />

2. Creating animations and parameter: The app uses the parameters "timer_hour", "timer_minute" and "timer_second" to set the correct time. You can make an animation controller with 3 blend tree's. For the blend tree's you can create two animations. One for settings the material property to 0 and one where the material property is at 100. This can also be done in VRCFury. The "Counter example" in the unity project has the required setup for the timer. You can drag the Counter parameter in your avatar or copy them elsewhere.
<img width="781" height="1169" alt="a3d5ed4f-c083-406e-8af1-2219bf86ad30" src="https://github.com/user-attachments/assets/77bb990c-9bdf-4652-b7dc-a386c924031d" />

## Finishing up

After following these steps you should now have a full leashing system or part of the system. You can test the system by using "Avatar's 3.0 Emulator". Make sure you enable OSC under "Tools > Avatars 3.0 Emulator > OSC Control Panel" make sure the option "Open Socket" is enabled. You can start up the app and enter play mode in unity. In the Game windows you should be able to grab your leash by click holding it with you house and moving it. The graphic in the app should change and if you pull hard enough you should see you avatar move in Unity.

After uploading your avatar and entering VRChat, don't forget to [enable OSC](https://docs.vrchat.com/docs/osc-overview#enabling-it) in your radial menu.