<p align="center">
  <img width="500" alt="Prefabs" src="http://airpointr.github.io/unity/wiki/prefabs.png"/>
</p>

## AirPointr
The AirPointr prefab contains a simple game object that holds the [AirPointr](https://github.com/airpointr/unity/wiki/AirPointr-Script-Properties) script.

## ScreenPointer
The ScreenPointer prefab contains most of the components you need to get the AirPointr functionality on screen.
This prefab is for Editor Mode and GearVR, if you use Cardboard, please use the CardboardScreenPointer prefab.
The root object is a Canvas, therefore it is intended as UI element. 
<p align="center">
  <img width="500" alt="ScreenPointer script" src="http://airpointr.github.io/unity/wiki/ScreenPointerPrefab_Script.png"/>
</p>
The ScreenPointer script prevents a few properties:

**Pointer Activation** 
enables/disables the "Activation" game object that is attached to this prefab. With Activation enabled, you have to enable the pointer with a [Circle](https://github.com/airpointr/unity/wiki/Gestures#circle) and disable it by using the lock symbols (you will see them in the upper corners of your screen when you use the prefab).

**Passthrough Texture**
enables/disables the "RawImage" game object that is attached to this prefab. The RawImage object is a canvas itself and has a Passthrough script to render the camera image onto its RawImage component. It also contains a text output for frames and events per second, which can be activated/deactivated at the Passthrough script in the Editor.

**Projection Mode** 

*Screen Size:* Uses the size of the screen for pointer position calculation.

*GearVR Size:* Will rescale your canvas for optimal usage with GearVR.

*Cardboard Size:* Use for Cardboard only! Won't work with the ScreenPointer prefab, you have to use the CardboardScreenPointer prefab. Does different pointer position calculation for optimal use with Cardboard.

*Defined Size:* You can define your own size in which the pointer position is calculated. The sizes for width and height have to be set below. This is currently used at the WorldSpacePlane prefab.

**Defined Width** Defined width if you use "*Defined Size*" as projection mode.

**Defined Height** Defined height if you use "*Defined Size*" as projection mode.

**Pointer Visibility**

*No Control:* This script will not change anything about the Pointers visibility.

*Visible At Movement:* The pointer is only visible if there is valid pointer data (pointer gets invisible if no fist/object could be tracked).

*Color Change:* The pointer chnages its color basing on the presence of valid data (pointer gets dark grey if no fist/object could be tracked).

*Invisible:* The pointer image will be invisible at all times. Can be useful if you just want the pointers position without the image (the position can still be read from the "Pointer" objects position).

<p align="center">
  <img width="400" alt="ScreenPointer prefab" src="http://airpointr.github.io/unity/wiki/ScreenPointerPrefab.png"/>
</p>
Between the root and the Objects, there is a "ScalingCanvas", allowing you to change the canvases size. This will change the size of every component of the prefab. If you add UI elements, its suggested to add them as children of the "ScalingCanvas" for compytibility with different scaling.

## ScreenPointerQuad
This Prefab shows the same functionality as ScreenPointer without the use of the UI-Elements. It is ideal for the integration of AirPointr as an Worldspace Object. It is build from
several instances of the Primitve Object "Quad".

## WorldSpacePlane
A small world space rendered version of the ScreenPointer prefab.

## CardboardScreenPointer
A heavy version of the ScreenPointer prefab which contains literally 2 running versions of the ScreenPointer prefab. Like in the ScreenPointer prefab, the root object holds the ScreenPointer script which controls every underlying object.
To use Cardboard with this prefab you have to set the Render Camera for "CanvasLeft" and "CanvasRight" to the left/right camera of the Cardboard camera rig you use (Render Mode has to be set to Camera Space). 
<p align="center">
  <img width="400" alt="Virtual Reality" src="http://airpointr.github.io/unity/wiki/CardboardScreenPointerPrefab.png"/>
</p>

