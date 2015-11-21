The following properties will be shown in the Unity Editor as part of the AirPointr GameObject (use the AirPointr Prefab to include it into your project). Please note that these values will only be used during Initialization-phase, any changes to these values during the application life-cycle will have no effect. Please have a look at the SDK how to change certain options during the runtime.

<p align="center">
  <img width="500" alt="AirPointr Unity Properties" src="http://airpointr.github.io/unity/wiki/unity_menu.png"/>
</p>

**Autostart**: Autostart AirPointr during game startup. AirPointr can be completely disabled by disabling the GameObject that holds the AirPointr script.

**Pointer**: Enable or disable real-time pointer detection. Disabling the pointer reduces CPU load but all pointer related gestures such as “circle” are disabled too.

**Pointer Smoothing**: The pointer is updated at a lower frequency than the application itself. This option enables smoothing of the pointer position.

**Pointer Border**: Clamp the pointer using a border. When entering the border-area, your application can tell the use that he is about to leave the field-of-view of the camera.

**Swipe**: Enable or disable Swipes in Up/Down and Left/Right direction. These gesture do not need to have the “Pointer” option to be enabled.

**Camera Passthrough**: The camera preview image is copied using a shader to a Texture2D. Note: AirPointr needs to be restarted (activate/deactivate) to take effect.

**Camera (In-Editor)**: You can either select the “Webcam”-mode (camera looking at you) or the “Head Mounted”-mode (camera is placed on your head and looks down such as a HMD).