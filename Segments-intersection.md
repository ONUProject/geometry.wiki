**Statement**

Two segments are given in the plane with integer coordinates of its endpoints in Cartesian coordinate system. Determine whether they intersect (have a common point).

**Input**

The first line contains the coordinates of the first endpoint of the first segment, the second line - the second endpoint of the first segment. The third and fourth lines - the corresponding coordinates of the second segment. The coordinates are integer, their absolute value do not exceed 10000.

**Output**

Print the word "Yes", if segments have common point, or "No" - otherwise.

**[Solution](https://github.com/ONUProject/geometry/blob/master/Segments%20intersection)**

Function _sgn_ receives a number _n_ and returns -1 if _n_<0, 1 if _n_>0 and 0 if n==0.

Function _intersect_linalg_ receives coordinates of ends of segments. It returns True if segment intersect at single point, False if they are parallel, and changes value of global varaible _match_ if they match.