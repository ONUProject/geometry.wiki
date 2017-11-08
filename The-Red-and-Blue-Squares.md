[Code of the program](https://github.com/ONUProject/geometry/blob/master/TheRedAndBlueSquares.cpp)  

**Condition of the problem**  
Petrik and Vasil'ko prepared to the coming test ”perimeter and area of figures”. Petrik drew some geometrical figure. And painted some cells with blue color. Vasil'ko calculated the perimeter of the figure and drew the maximal number of red squares so that the perimeter of new figure remained the same. Write the program, that for the given coordinates of the painted blue squares finds the most amount of red squares that you can draw in such way, that the perimeter of new figure does not change after the set co-ordinates of the painted out dark blue squares.  

**Input**  
The first line contains one number **_n (0 < n < 40404)_** - the quantity of blue squares. Each of the next **_n_** lines has two numbers **_x, y_**  
**_(-101 ≤ x, y ≤ 101)_** that contain the coordinates of left lower corners of blue squares.  
Every blue square has one common point with one of the other blue square. The figure, formed with blue squares, is connected.  

**Output**  
The number of red squares.

**Solution**
Function **_dfs_** searches the perimeter of the figure which consists of squares, which have at least one commnon side with another. Using this function we find the perimetr of the given figure. The largest square of the figure with integer sides which perimeter equals the given is the square of the rectangle, which sides respectively equal  
![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5Clfloor%20p/4%20%5Cright%20%5Crfloor)  
and  
![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5Clceil%20p/4%20%5Cright%20%5Crceil).  
**_p_** is the perimetre of the figure.  
If it's possible to locate the given figure in such rectangle, then the differnce between the rectangle's square and the quantity of blue squares is the answer.
Else we should build the rectangle, with a given perimeter, one side of which equals the maximum of change **_x_** or **_y_** coordinate in the given figure. Then differnce between the rectangle's square and the quantity of blue squares is the answer.