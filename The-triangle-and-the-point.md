**Statement**

The coordinates of the vertices of triangle and one more point are given in Cartesian coordinate system. Determine whether the given point belongs the triangle.

**Input**

The four lines contain two numbers - the points coordinates. The first three lines contain the coordinates of triangle vertices, the fourth line - the coordinates of the tested point. All coordinates are integer, for every point (x, y) the following condition is true: -10000≤x, y≤10000.

**Output**

Print the word "In", if the point is inside a triangle or on its border, or "Out" - if outside.

**[Solution](https://github.com/ONUProject/geometry/blob/master/The%20triangle%20and%20the%20point)**

If the point belongs the triangle, it lies on the same side relative to all lines on which lie sides of the triangle. So, we substitute coordinates of the point in formulas of this lines. If the result values are the same sign, the answer is "In". Otherwise - "No".