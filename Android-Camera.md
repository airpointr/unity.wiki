Unity provides a [WebCamTexture](http://docs.unity3d.com/ScriptReference/WebCamTexture.htm) that provides access to the camera live-preview image. The current implementation does not provide access to the Android camera nor does it provide good performance (it seems that several copy-steps are used).

The API exposed the Android Camera using AirPointr.CameraHandle. Currently this is a [android.hardware.Camera](http://developer.android.com/reference/android/hardware/Camera.html) object. Please read through the Unity documentation how to access [Android/Java classes](http://docs.unity3d.com/Manual/PluginsForAndroid.html). Please note, that the Android camera might not be initialized during startup. Make sure that the object is valid before accessing. As the application loses focus the camera object is dropped (other apps like the photo app should now be able to access the camera). Therefore a re-initialization of the camera object is needed if the application gains focus again, thus the application has to get a new handle.

**Any changes to the camera object may result in unexpected behavior during gesture processing.**

```c#
// access the handle (may be null)
AndroidJavaObject androidCamera = AirPointr.CameraHandle;
// stop the camera preview (no more frames)
androidCamera.Call("stopPreview");
```