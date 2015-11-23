The Unity Asset uses several scripts to interface to native libraries. Visual Studio and MonoDevelop are able to parse the scripts and provide you type-suggestions for properties, methods and attributes.

Please have a look at the API documentation: <http://airpointr.github.io/unity/doxygen>.

## How to access the AirPointr event structure
```c#
using UnityEngine;

public class Startup : MonoBehaviour 
{
	// Update is called once per frame
	void Update ()
	{
		// Did we have an update since the last frame
		if(AirPointr.Input.didUpdateThisFrame)
		{
			// Access pointer info
			if (AirPointr.Input.hasPointer)
			{                
				float x = AirPointr.Input.pointerX;
				float y = AirPointr.Input.pointerY;
			}

			// Access swipe gestures
			bool swipeLeft = AirPointr.Input.isLeftSwipe;
			bool swipeRight = AirPointr.Input.isRightSwipe;

			// Get the live-camera image
			Texture2D liveCameraPreview = AirPointr.CameraTexture;

			// Get circle gesture
			bool clockwiseCircle = AirPointr.Input.isCircleClockwise;
			bool counterClockwiseCircle = AirPointr.Input.isCircleClockwise;
		}
	}
}
```