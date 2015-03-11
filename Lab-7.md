This lab will teach you how to animate things in 3DS Max.

## Animation
Animation is the change of a property of an object over time. In 3DS Max, this is supported through keys and the animation bar as well as the curve editor and dope sheet. The curve editor and the dope sheet are more advanced so we will focus on the animation bar.

### Animation Bar
![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/1.png)

This is the animation bar. Note the following colorized areas:

* **Blue:** The animation slider/timeline where we can see and set our current frame.
* **Red:** Keyframe controls.
    * *Set Key* toggle puts 3DS Max into keyframe mode. You could reposition assets or set properties in the scene and set/update keyframes in this mode.
    * *Key Icon* creates a keyframe for the currently selected object/property in the current frame
* **Yellow:** VCR-style timeline controls including play/pause, fast forward, reverse, previous frame, next frame, and timeline properties (bottom right)

### Animating Properties
In 3DS Max, animation involves creating a keyframe for the value of a property on a particular frame then creating other keyframes on other frames with different values for the property.

#### Basic Animation Exercise
Let's practice this with basic properties like position and rotation.

1. Create a sphere and a box somewhere in your scene then enter set key mode. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/2.png)
2. Move the timeline slider to frame 23 then select both objects. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/3.png)
3. Add a keyframe for both objects by clicking the key icon in the keyframing tools area. Notice that this visibly creates a keyframe for these objects at the current frame. You could always see the keyframes created for a particular object by selecting that object; the timeline will refresh to show the keyframes set for that object only. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/4.png)
4. Move the slider to frame 45, move, rotate, and scale the box only, then create a keyframe for the box. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/5.png)
5. Move the slider to frame 37, move, rotate, and scale the sphere only, then create a keyframe for the sphere. Notice that as you move the slider, the box animates even though it is not the selected object. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/6.png)
6. We can copy keyframes as well. Select the sphere, hold shift, then drag the keyframe over in frame 23 to frame 45. This should create a copy of that frame in frame 45. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/7.png)
7. Adjust the current animation segment by opening the animation properties dialog (VCR controls, bottom-right button). ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/8.png) ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/9.png)
8. Set the start time to 23 and the end time to 45 then hit ok. Notice that the timeline has now changed to only show that segment. Data outside this segment has not been deleted, it is only hidden. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/10.png)
9. Let's preview our animation by hitting the play button. Notice that 3DS Max now moves the timeline on its own at the rate of however many frames per second that was indicated in the animation properties dialog (by default, 30).

### Other Properties Exercise
We could also animate other properties than transformation.

1. Add a taper modifier to the sphere. Make sure that 3DS Max is no longer auto looping.
2. Go to frame 23. Click the button that says *Key Filters* and update the key filters so everything is off except modifiers then close the dialog. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/11.png)
3. Having the sphere selected and on frame 23, click the key icon and notice the colour of the keyframe change to a dark green. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/12.png)
4. Go to frame 34. Update the taper amount to 10. Click the key icon. Notice that another dark green keyframe is now created here. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/13.png)
5. Copy the sphere's frame 23 to frame 45. Notice that if you play the animation now, the sphere animates through its taper keys.

### Object Linking/Parenting/Hierarchy
In class, we will look at the transformation hierarchy. This is crucial to understanding how the skin modifier works which we will look at next class.

### Skin
Skinning is how we can connect parts of a mesh to a skeleton. For today's exercise, we will create a simple skeleton made of 5 bones. Let's start with this:

1. Create 5 dummies:
    * root
    * left
    * right
    * spine1
    * spine2
    * Attach them such that root is left, right, and spine1's parent and spine1 is spine2's parent. Position them as you see in the image, use the grid squares to tell you the position of each dummy: ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/skin1.png)
2. Create a mesh as you see in the following two pictures:
![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/skin2.png) ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/skin3.png)
3. Add the skin modifier to the mesh. Click the **Add Bones** button, select all bones in the dialog that comes up, then click the **Select** button in the dialog. ![](https://googledrive.com/host/0B9uYZjwhfi-xX2hpR05SM2hjMjQ/skin4.png)