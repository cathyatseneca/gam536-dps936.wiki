In this lab we will explore 2 things:
* L-Systems
* Simple UI's in 3DS Max

## L-Systems

L-Systems (Lindenmayer Systems) is made up of an initial string that can be modified using a series of production rules that will expand the initial string along with a way to translate the string into a geometric structure. To create a shape using an L-System, you will therefore need the following:

1. A number of symbols that you will use to represent an some drawing instruction
2. An initial string made of symbols that you had defined earlier
3. A set of rewriting rules that will modify existing string using a set of rules
4. A drawing function that will take your string and draw the shape.

For this, lab we will use the following grammar rules (found from wikipedia)
```
    variables : A B
    constants : + −
    start  : A
    rules  : (A → B−A−B), (B → A+B+A)
    angle  : 60°
```
the variables and constants are the allowed symbols in the string. Write the following functions:
```
fn draw codeString
```
The turtle (think of it like an invisible cursor) begins its life at the origin facing positive x (to the right of screen).  This function draws a series of cones one after the other as described by the code string.  A and B both draws a cone in the heading of the turtle and repositions the turtle at the tip of the cone after it is drawn.  + turns the turtle 60 degrees to left.  - turns the turtle 60 degrees to the right.

Test the turtle using the string: "A+B+A-B-A-B-A+B+A"

You should see your cones arranged in this pattern when viewed through the front:
![](http://scs.senecac.on.ca/~catherine.leung/loop.png)

```
fn substitute codeString
```
This function takes a string and applies the production rules to it's current contents.  For example if the codeString was "A", this function would change it to "B-A-B".  If the codeString was "B-A-B", it would change it to:
"A+B+A-B-A-B-A+B+A"

```
generate codeString numGenerations
```
This function applies the substitution rules numGeneration times to codeString


By writing and calling these 3 functions, your program will be able to produce the following patterns with your cones:

![](http://upload.wikimedia.org/wikipedia/commons/2/23/Serpinski_Lsystem.svg)