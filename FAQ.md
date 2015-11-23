1. [How to enable AirPointr in the Unity Editor](#1)
2. [Samsung's devices work great, X has a lower performance](#2)
3. [The pointer tracking does not work reliable](#3)
4. [In-Editor mode seems to break when using -force-opengl](#4)

***
<a name="1"></a>
## How to enable AirPointr in the Unity Editor

AirPointr supports In-Editor usage only for the OpenGL Unity Runtime. Please refer to [InEditor Support](https://github.com/airpointr/unity/wiki/InEditor-Support) how to enable In-Editor support on your platform.

<a name="2"></a>
## Samsung's devices work great, X has a lower performance

SAMSUNG devices, expecially the Galaxy phones, provide enhanced camera access. AirPointr uses these features if they are available during startup. Other manufacturer might not provide these features, therefore performance is lower. For example AirPointr works best with a 60Hz camera preview.

<a name="3"></a>
## The pointer tracking does not work reliable

AirPointr uses the rear-facing camera to track motion. Several factors increase tracking quality
- Steady movement of the hand (scene change detection might lose the hand if you move very fast or too slow)
- Day-light environments (low-light environments results in noisy image quality)
- Making a fist with your hand (AirPointr does not care about the pose of your hand, but a fist seems to work most reliable)

<a name="4"></a>
## In-Editor mode seems to break when using -force-opengl

**Please make sure you are running the latest GPU driver.**

On Windows DirectX/Direct3D is the default runtime to display 3D content. Most GPU vendors provide good OpenGL support, but especially Intel GPUs seem to have problems when using OpenGL.

