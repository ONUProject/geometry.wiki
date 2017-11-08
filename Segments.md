[Code of the program](https://github.com/ONUProject/geometry/blob/master/Segments.cpp)  

**Condition of the problem**  
Cut a segment with length L on the most quantity of parts the lengths of which are natural numbers, that from them it is not impossible to make a single triangle.  

**_Input_**  
The length of the segment 
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7BL.%5C%2C%204%5Cleq%20L%5Cleq%202000000000.%7D)  

**_Output_**  
The required number of parts.

**_Solution_**  
A triangle can't be built of three given segments if sum of any two segments is shorter than the length of the third one.
Then the most quantity of segments we'll get if the lengths of the **_N_** segments will respectively equal first **_N_** elements of Fibonacci sequence. So we have to count the quantity of first **_N_** elements of Fibonacci sequence, sum of which doesn't exceed **_L_**.