[Code of the program](https://github.com/ONUProject/geometry/blob/master/Points.cpp)  

**Statement**  
On a plane are set **_N_** points. Separately on a plane two base points are set.  

Write a task program POINTS, which can find the maximal quantity of points which will get in a bar created the pair of parallel lines arbitrarily of conducted through base points. It is not needs to include base points to the sum of points. If a point lies on a line you must account it in a sum.

**Input**  
The first line contains one integer **_N (0 ≤ N ≤ 10000)_** - the qauntity of points. The second line contains the coordinates of two base points in the format 
![](http://latex.codecogs.com/gif.latex?%5Cmathit%7B%5Cmathbf%7Bx_%7B1%7D%2C%5C%2C%20y_%7B1%7D%2C%5C%2C%20x_%7B2%7D%2C%5C%2C%20y_%7B2%7D%7D%7D)
. Each of next N lines contains the co-ordinates of the point of plane in the format **_x, y_**. Coordinates of points are integers, which does not exceed **_10000_** by the module. Base points differ at least one coordinate.  

**Output**  
Print one integer - the maximal quantity of points, which will be in a bar, which will be formed the optimum conducted parallel lines through base points.

**Solution**  
The required parallel straights can be drawed in such a way that one of them will pass through at least one of the points from the set. So we have to draw **_2n_** pairs of parallel straights and count the quantity of points which belong to the formed band in each case. The maximum of recieved results is the answer. It's necessary to note that if one of points from the set coincides with one of basic points we shouln't try to draw the straight, which passes throught these two (in fact one) points.
