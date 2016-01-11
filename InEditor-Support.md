**In-Editor Support is still experimental.**

The In-Editor Support enables you to test gestures within the Unity editor. AirPointr uses the webcam to recognize gestures. Please note that recognition quality depends on the image quality of the webcam (and provided frame-rate). Good results have been archived with the Logitech C525.

**The In-Editor Support only works when Unity was opened with "-force-opengl".**

<p align="center">
  <img width=500" alt="In-Editor Support" src="http://airpointr.github.io/unity/wiki/editor.gif"/>
</p>

## Editor: Webcam or Head-Mounted

The In-Editor support comes with two modes. In the **Webcam** mode the webcam is supposed to be placed like a Skype webcam in front of you, facing into your direction. The **Head-Mounted** mode requires the webcam to be placed on your head, just like the rear-camera of a mobile HMD looking in the same direction you do.

<a name="windows" />
## Enable In-Editor Support for Windows

On Windows you need to enable the OpenGL runtime for Unity. Please start Unity with the **"-force-opengl"** command line argument. To change the command line argument, simply right-click on the Unity shortcut file in explorer and select the 'Properties' menu item: Then, click append "-force-opengl" to the target as seen below.

<p align="center">
  <img alt="In-Editor Support" src="http://airpointr.github.io/unity/wiki/editor.png"/>
</p>

## Enable In-Editor Support for Mac

On a Mac you need to enable the OpenGL 2.0 backend. Under MacOS, you can launch Unity with the OpenGL 2.0 backend from the Terminal by typing:

<code>
/Applications/Unity/Unity.app/Contents/MacOS/Unity -force-opengl
</code>

You may want to create an AppleScript to automate this process, see 
[MacOS Command Line Script](http://superuser.com/questions/16750/how-can-i-run-an-application-with-command-line-arguments-in-mac-os).
