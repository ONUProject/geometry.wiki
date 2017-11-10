**Statement**

n points are given on the plane with their Cartesian coordinates. Find the polygon with minimum perimeter that contains all these points. It is known that the desired polygon has non-zero area.

**Input**

The first line contains the number of points n (3 ≤ n ≤ 1000) on the plane. The next n lines give the coordinates xi, yi (-10000 ≤ xi, yi ≤ 10000) of these points. All input numbers are integers, all points are distinct.

**Output**

Print the perimeter of the polygon with one digit after the decimal point.

**[Solution](https://github.com/ONUProject/geometry/blob/master/Convex%20hull)**

This solution is simply an implementation of [Graham-Andrew algorithm.](https://en.wikipedia.org/wiki/Graham_scan)