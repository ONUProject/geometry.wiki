**Line and squares**

In a rectangular Cartesian coordinate system defined by two straight line belonging to her points (0, W) and (100N, E). Also raisedN2squares with sides parallel to coordinate axes. Square ofSi,jis the coordinate angles (100i, 100j) and (100i - 100, 100j - 100), i, j = 1, 2, ..., N. Required to find the number of squares having a common point with the line.

 **Input**

The first line contains three integers, N, W and E, separated by spaces.

1 ≤ N ≤ 100, 0 ≤ W, E ≤ 100N, all numbers are integers.

 **Output**

Output a single number - the number of squares.

**Solution**

We need to find if the line  has a point with a square. We can check that by using identity of line crossing two points.  We just need to check signs of line that go trough every pic of square. If we find that lines have different signs that mean that somewhere square has zero point that is common point we are looking for.