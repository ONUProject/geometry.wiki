[Code of the program](https://github.com/ONUProject/geometry/blob/master/Spider%20and%20Fly%202)

**Statement**

In the empty rectangular room with the length **А**, the width **В** and the height **С** the fly fall onto the floor and fall a sleep. A spider which is lying on one of the walls or on the floor, or on the ceiling, starts moving to the fly by the shortest path.

What distance will it cover?

**Input**

The first line contains the sizes of the room **А**, **В**, **С**. The second line contains the coordinates of the fly on the floor **X1**, **Y1**, (**0** ≤ **X1** ≤ **A**, **0** ≤ **Y1** ≤ **B**). The third line contains the coordinates of the spider **X2**, **Y2**, **Z2**, (**0** ≤ **X2** ≤ **A**, **0** ≤ **Y2** ≤ **B**, **0** ≤ **Z2** ≤ **C**). All input values are integer nonnegative numbers less then or equal to **500**.

**Output**

The only number – the distance which will be covered by the spider with two digits after the decimal point.

**Solution**

Our function **dl** finds the distance between the two points. Function **ans** deploy our room and works only if **z1!![](https://www.codecogs.com/latex/panels/relations.gif)c** or **x1=0** or **x1=a** or **y1=0** or **y1=b**. If it is not, then we consider 4 cases: **x1=0**, **x1=a**, **y1=0**,  **y1=b** and take minimum of them. The answer of the problem will be minimum of the current answer and the answer received by perpendicular lowering of the spider down plus distance between **(x1,y1)** ans **(x2,y2)**.