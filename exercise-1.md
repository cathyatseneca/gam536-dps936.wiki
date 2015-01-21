This excercise will help guide you through the process of turning a reference image into a 3D model. The image below will act as our reference image:

![](http://fc08.deviantart.net/fs71/f/2013/315/b/c/wooden_cart_by_ahmadturk-d6tvm7s.jpg)
http://fc08.deviantart.net/fs71/f/2013/315/b/c/wooden_cart_by_ahmadturk-d6tvm7s.jpg

### Step 1: Break down the model

If you attempt to make the model from just one cube through sub-object editing, you will actually end up with a higher poly count than expected.  Instead, you should think about how the entire object can be broken up into different pieces, model each piece separately and then attach everything together into one whole object.  It will also make your work less overwhelming as you can break it down and work on it separately.

From the image above, we can break this down into pieces (apologies if I use the wrong terms for wagon parts):
 
* wagon handles
  * wagon handle
  * hooks on handle
  * wagon handle attachment crossbeam
* wagon wheels
  * wheel (round part)
  * spokes
  * axle
  * axle cap
  * fender
    * fender pegs
* wagon base(under part)
  * sides, side support (wooden), 
  * railing
  * railig support (iron)
* wagon seat
  * bench
  * back rest
  * supports
* main body
  * floor
  * back
  * front (wooden piece)
  * railing (arc)
  * railing bars

Think about drawing the model as the same process as preparing parts to build the model.

### Step 2 identify the best basic shape for each part.

* wagon handles
  * wagon handle  - box
  * hooks on handle
  * wagon handle attachment crossbeam
* wagon wheels
  * wheel (round part)
  * spokes
  * axle
  * axle cap
  * fender
    * fender pegs
* wagon base(under part)
  * sides, side support (wooden), 
  * railing
  * railig support (iron)
* wagon seat
  * bench
  * back rest
  * supports
* main body
  * floor
  * back
  * front (wooden piece)
  * railing (arc)
  * railing bars

### build each piece individually

Based on each piece as identified above, build out your model.  Clone duplicates to avoid duplication of work.

### Attach together

Once pieces are completed, attach them together to form a whole model

### Reduce triangles

Remove any unseen triangles.  For example, the front of the wagon began as a box.  The bottom of the box will always sit on the body of the wagon and thus, the triangles of that piece will never be seen so they can be safely removed.  You do have to consider whether or not the model will ever be animated.  If you never plan to animate your model for example, the bottom of the wheel touching the floor will never be seen.  However, if you do plan to animate it then those polygons can be rotated into view during animation so you need to be careful about what to remove.
