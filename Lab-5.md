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


