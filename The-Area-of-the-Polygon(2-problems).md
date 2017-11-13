[Code of the program](https://github.com/ONUProject/geometry/blob/master/The%20Area%20of%20the%20Polygon(2%20problems))

**Statement**

 The coordinates of **n** consecutive points of polygon are given. Find the area of the polygon.

**Input**

 The number of polygon vertices **n** is given in the first line. In next **n** lines the integer coordinates of consecutive vertices **xi**, **yi** are given. It is known that **3** ≤**n**≤ **1000**, **-1000** ≤**xi**, **yi**≤ **1000**.

**Output**

 The area of the polygon with **3** digits after the decimal point.

**Solution**

 We must break the polygon onto the trapezium by drawing perpendiculars to the axis **x**. Then we simply sum up the trapezium areas. Squares must be calculated by passing the coordinates of the polygon clockwise.