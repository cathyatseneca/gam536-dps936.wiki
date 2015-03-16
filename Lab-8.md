This lab is all about Maxscript.  Maxscript is a programming language that is built into 3DS Max and allows you to work with max programmatically.

Detailed notes are going to be done in the course notes.

For this lab, please create a file called lab8.ms
For questions, please put answers in a comment at the top of the file.  Please code under the answer comments.

## Set up your dev environment
You can use either the built in code editor, sublime or notepad++ to edit your source code.  Pretty much any of them will do.  What you use is entirely up to you.  There are plugins available for both notepad++ and sublime.

## Exploring maxscript through the listener

Open up the max listener

Try typing the following into the listener in the white area (I find that copy and paste does not work so just type it... I've kept it pretty short)  Note that putting this into a file then running the script will do nothing as there is no explicit output statement.
```
5+3*2
8/3
8/3.0
a = 8
b = 3
a/b
a = 8.0
b = 3
a/b
```

    Question 1: does integer division behave the same as it does in C/C++?
    Question 2: do variables have an explicit non-changing type?

### Turn on MacroRecorder

Please turn on your macro recorder and then in your ui, draw a cone
   
    Question 3: What do you see in your macro recorder when you do this?

what you see is the maxscript command (sort of) for creation of a cone.  You can use it in your code.  Try typing in the command in the listener with a position different from where you drew the first and see what happens.

### 

### Write the following functions:

Write a function called generateGrass that will take the following parameters:
* length - size of the grassy field along x axis
* width - size of the grassy field along y axis
* centre - a vector that provides the centre of the grass the field, default it to [0,0,0]
* numBlades - a number representing how many blades of grass to draw
* maxBendAngle - a number representing the maximum angle of bend a blade of grass
* minHeight - minimum height for a blade of grass
* maxHeight - maximum height for a blade of grass

Your function will generate in the scene, a field of grass (made of 5 sided cones with 4 height segments each).  Each blade of grass can be bent for to a random angle between -maxBendAngle and +maxBendAngle and with a height that is random between minHeight and maxHeight.  Each blade of grass is randomly positioned on a area at the height position specified by the z component of centre.  This area is of size length along the x axis and width along the y axis.  It is positioned so that centre is the in the centre of the area.  There are a total of numBlades of grass

