All gestures are exposed through the [AirPointr API](https://github.com/airpointr/unity/wiki/API). Please make sure that you have enabled each gesture, see [AirPointr Properties](https://github.com/airpointr/unity/wiki/AirPointr-Script-Properties).

<a name="pointer" />
## Pointer

The Pointer gesture provides a real-time computer mouse-like input. The pointer event includes the position in X,Y-coordinates.

<p align="center">
  <img width="500" alt="Virtual Reality" src="http://airpointr.github.io/unity/wiki/asteroids.gif"/>
</p>

**Use cases**
- Input for games
- Interactive with User Interfaces

<a name="swipes" />
## Swipes

The Swipe gesture works in left and right direction. You can increase the recognition rate by reducing the swipe motion speed.

<p align="center">
  <img width="500" alt="Virtual Reality" src="http://airpointr.github.io/unity/wiki/swipe.gif"/>
</p>

**Use cases**
- Forward to next item in a list
- Hide popup message

<a name="circle" />
## Circle

The Circle gestures works clockwise and counter-clockwise. It is based on the pointer traction, therefore the pointer must be enabled to receive circle gestures. The event structure also includes the angle of the hand relative to the circle.

<p align="center">
  <img width="500" alt="Virtual Reality" src="http://airpointr.github.io/unity/wiki/circle.gif"/>
</p>

**Use cases**
- Lock / Unlock touchless input for your project
- Volume and playback control


