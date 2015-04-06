In this lab you will create UI dialogs for the grass generation function in lab 8.  You are allowed to add extra parameters to the functions to allow for more UI options (the original ones have to be there). 

Reference link: http://docs.autodesk.com/3DSMAX/16/ENU/MAXScript-Help/files/GUID-E421933F-958E-42FD-80A1-D66F2A2C0A06.htm 

The grass generation function currently accepts the following:

*     length - size of the grassy field along x axis
*     width - size of the grassy field along y axis
*     centre - a vector that provides the centre of the grass the field, default it to [0,0,0]
*     numBlades - a number representing how many blades of grass to draw
*     maxBendAngle - a number representing the maximum angle of bend a blade of grass
*     minHeight - minimum height for a blade of grass
*     maxHeight - maximum height for a blade of grass

For the following ui elements for each of the above:

* length and width use a spinner
* centre should be inputted with 3 editable text boxes with a label under each for x, y and z (default to 0, 0, 0)
* numBlades, min and max height should be 3 sliders
* for max bend angle, use the angle UI element

The UI should also include a button at the bottom with the word "create" in it.  When the button is pressed your function to generate grass should be called.

If you wish, you can also add a colour option for your function and add a colour picker to your UI.  This is not mandatory but might be neat to add for you.

