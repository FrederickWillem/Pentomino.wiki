# Pentomino: An Object
Java is an object-based programming language. This does not mean physical objects, but rather the concept of it. Pentomino is such an object in our program. Just like a cube requires a width, height and length as its characteristics, a Pentomino requires an array of int-arrays (int[][]), in order to create a field in which the 2D shape of the pentomino can be displayed. 

## Basic info
At the top you'll see 3 variables: int[][] shape, Color color and int id. This int[][] shape is the 2D representation of the pentomino. Color and ID currently have no use; Color can be used to display the pentominoes in a GUI and ID is a remnant from my old code. Do not pay any attention to these as of yet.

## Pentomino(int[][] shape)
In the constructor, you'll see that a Pentomino (for now) only asks for one thing: int[][] shape. We then set the shape of the pentomino (this.shape) to be the same as the shape we put in. Example: a pentomino with an input shape of {{0, 0, 1}, {0, 1, 1}, {0, 1, 1}} will create a shape that looks like a "P".

## getShape()
Next up, we have a getter for the shape called getShape(). All this does is return the shape which the user has put in, so if we take the previous example, we would get {{0, 0, 1}, {0, 1, 1}, {0, 1, 1}} back.

## GetPinPoint()
The next method is a bit harder to understand: We make use of a so-called Point object which is standard in the java.awt library. In essence, you can create a Point with an X and Y coordinate, using new Point(x, y). For every Pentomino we have a so-called "pinpoint". When attempting to place a shape, the code will place the pinpoint of the pentomino on the cell being checked. The pinpoint is always on the left-most and top-most cell of the pentomino. So, for the pentomino X it is on row 1 and column 0.

## GetRotatedFormat(int rotation)
As said in the comment line, rotation will always be equal to 0, 1, 2 or 3, due to %4. 1 stands for a 90-degree rotation clockwise, 2 for a 180-degree rotation and 3 for a 270-degree-rotation. Because of so-called pass-by-reference in java, we have to create a new int[][] to rotate and return. Depending on whether you rotate it an even or odd number of times, the height of this array must be equal to the height of the original, or the height must be equal to the width of the original (same counts for width). Example: 3x2 becomes 2x3 if you rotate it once, but will remain a 3x2 if you rotate it twice. The next few lines then loop through the array, and fill in the elements in the right spot (best way to see how it does that is to use paint or something and see for yourself what it looks like to rotate an int[][]). We then return this new int[][] that has been created back to the user.

## getHorizontalMirroredFormat()
Works almost the same as the previous method; horizontally mirrors the pentomino you call it on and sends a new int[][] back to the user; original pentomino stays unchanged.