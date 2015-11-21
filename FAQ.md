## How to enable AirPointr in the Unity Editor

AirPointr supports In-Editor usage only for the OpenGL Unity Runtime. Please refer to [Editor Support](https://github.com/airpointr/unity/wiki/EditorSupport) how to enable In-Editor support on your platform.

## SAMSUNG runs great, X has a lower performance

SAMSUNG devices, expecially the Galaxy phones, provide enhanced camera access. AirPointr tries to use these features if they are available. Other manufacturer might not provide these features, thus performance is lower. For example AirPointr works best with a 60Hz camera preview.

## The pointer tracking does not work reliable

AirPointr uses the rear-facing camera to track motion. Several factors might decrease tracking quality
- Very fast movement of the hand (scene change detection will lose the hand from one frame to another)
- Very slow movement of the hand (scene change detection might not be able to distinguish between background and your hand)
- Low light environments (results in noisy image quality)


