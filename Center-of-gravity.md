**Statement**

Given the coordinates of the polygon vertices, find the coordinates of its center of gravity. The sides of the polygon are not in contact (with the exception of the neighboring - at the vertices) and do not intersect. The area of a polygon is not zero.

**Input**

The first line contains the number of vetices n (3 ≤ n ≤ 105). The following n lines contain the pairs of numbers - the points coordinates that do not exceed 20000 by absolute value. If you connect the vertices in the given manner, and join the first and last point, you'll obtain the polygon.

**Output**

Print two numbers with two digits after the decimal point - the coordinates of the center of gravity.

**[Solution](https://github.com/ONUProject/geometry/blob/master/Center%20of%20gravity)**

An arbitrary point c(0,0) is chosen, and then the position vectors of centers of mass of triangles, multiplyed by sign areas of the triangles formed by this point and points of the polygon are summed and divided by the area of the polygon. As a result, we get a vector with same coordinates as the center of gravity.

Funtion triang_centre receives coordinates of vertices of a triangle and returns the position vector of it's centre of mass.
Function triang_sqr receives coordinates of vertices of a triangle and returns it's sign area.