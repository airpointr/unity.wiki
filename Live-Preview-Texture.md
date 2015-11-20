Unity provides a [WebCamTexture](http://docs.unity3d.com/ScriptReference/WebCamTexture.htm) that provides access to the camera live-preview image. The current implementation does not provide access to the Android camera nor does it provide good performance (it seems that several copy-steps are used).

AirPointr provides a Texture2D object (see [AirPointr.CameraTexture](http://airpointr.github.io/unity/doxygen/class_air_pointr.html)) with the newest camera frame that is copied using a Shader from the native camera texture to a Unity texture. Furthermore the camera object itself is exposed through the Unity Android Plugin interface <http://docs.unity3d.com/Manual/PluginsForAndroid.html>. Access is provided via AirPointr.CameraHandle. Therefore you have full control of the Android camera as well as real-time access to the camera texture. At the time of writting a [android.hardware.camera](http://developer.android.com/reference/android/hardware/Camera.html>) is used. That might change in future releases.

## Enable the preview-texture (autostart)
<p align="center">
  <img alt="Virtual Reality" src="http://airpointr.github.io/unity/wiki/Passthrough.png"/>
</p>

## Enable the preview texture (runtime)

````c#
// enable the live-preview texture (no more updates to the Texture2D object)
AirPointr.PassthroughEnabled = true;
```

## Preview texture without AirPointr

If your application does not need gesture recognition during certain scenarios, you can completely disable gestures recognition for best performance and battery life and only enable the live-preview texture.

## Access the preview-texture

````c#
// get the live-camera texture
Texture2D liveCameraPreview = AirPointr.CameraTexture;
```

## Access the Android camera and stop the live-preview

**Please note: Any changes to the AirPointr.CameraHandle will/might break the gesture recognition.**

````c#
// access the handle (may be null)
access AndroidJavaObject androidCamera = AirPointr.CameraHandle;
// stop the camera preview (no more frames)
androidCamera.Call("stopPreview");
```