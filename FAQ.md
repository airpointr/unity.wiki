1. [How to enable AirPointr in the Unity Editor](#1)
2. [Samsung's devices work great, X has a lower performance](#2)
3. [The pointer tracking does not work reliable](#3)
4. [In-Editor mode seems to break when using -force-opengl](#4)

***

## How to enable AirPointr in the Unity Editor
<a name="1"></a>

AirPointr supports In-Editor usage only for the OpenGL Unity Runtime. Please refer to [InEditor Support](https://github.com/airpointr/unity/wiki/InEditor-Support) how to enable In-Editor support on your platform.

## Samsung's devices work great, X has a lower performance
<a name="2"></a>

SAMSUNG devices, expecially the Galaxy phones, provide enhanced camera access. AirPointr uses these features if they are available during startup. Other manufacturer might not provide these features, therefore performance is lower. For example AirPointr works best with a 60Hz camera preview.

## The pointer tracking does not work reliable
<a name="3"></a>

AirPointr uses the rear-facing camera to track motion. Several factors increase tracking quality
- Steady movement of the hand (scene change detection might lose the hand if you move very fast or too slow)
- Day-light environments (low-light environments results in noisy image quality)
- Making a fist with your hand (AirPointr does not care about the pose of your hand, but a fist seems to work most reliable)

## In-Editor mode seems to break when using -force-opengl
<a name="4"></a>

**Please make sure you are running the latest GPU driver.**

On Windows DirectX/Direct3D is the default runtime to display 3D content. Most GPU vendors provide good OpenGL support, but especially Intel GPUs seem to have problems when using OpenGL.

