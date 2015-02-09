In this lab we will create a texture stamp that can be "coloured" using photoshop.  

Due to limited resources, 3D assets in games cannot have many textures applied to them.  Instead it is more typical that each asset will only have 1 or 2 textures.

All textures are typically a power of 2 square size. (512X512),(1024X1024)

Thus, when we create our stamp, our stamp will also be a square shape.

We can then take the image and scale it to the power of 2 size it needs to be.

### Files

For this lab you will need the following files:

* [[https://scs.senecac.on.ca/~catherine.leung/stationplatformreduced.max]]
* https://scs.senecac.on.ca/~catherine.leung/unwraphelper.jpg

The first is a triangle reduced 3D model you are going to unwrap.  The second is an image that will help you see if your texture is stretched and the orientation of your applied texture.

### UVW Unwrap modifier

To start off

* convert the model into an editable mesh
* drag the unwrap help image onto your model
* apply a uvw unwrap modifier to your model

You will now get something like this:

![uvunwrap modifier applied](https://scs.senecac.on.ca/~catherine.leung/uvediting1.png)

### Setting up the unwrap work space

The unwrap process involves unwrapping individual pieces to ensure that the texture is properly oriented (this is relative to other things it is attached to) and not stretched.  To do this, you will be repeatedly:

* selecting an object (or faces) 
* unwrapping the object to ensure it is properly attached together and not stretched

To facilitate this, you should set up your workspace so that you know which object has been fixed and which ones still need work.  Suggestion is to do the following:

* Open the unwrap editor
* marquee select all objects and put them to the left of the square area
* When you work on an object put it in the square and ensure that the texture looks good
* move it to the right of the square area when done.

![uvunwrap modifier applied](https://scs.senecac.on.ca/~catherine.leung/uvediting2.png)

### To fix an object

* select the faces of an object
* apply the basic projection that best match that object (cylinder, box etc)
* adjust vertices and edgest to prevent stretching

### organize stamp

* place all the pieces back inside the square area.
* objects that are the same can occupy the same space
* objects that are different must not be on top of each other.
* faces with details like writing need a lot more space than faces without even if they are smaller.  For example the train platform is huge compared to a sign... but the sign will have more details and so it will need more space.