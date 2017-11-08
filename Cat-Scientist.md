[Code of the program](https://github.com/ONUProject/geometry/blob/master/CatScientist.cpp)  

**Statement**  
When the poet went out from the house he left for a cat **_N_** big fishes. The cat was chained up to oak. The length of chain was **_L_**. You have to calculate the quantity of day when the cat will senses the hunger. You know the coordinate of the chairman and the tail of each of the big fish. The cat will senses the hunger when he will eat less than **_K_** big fishes on the day. He can eat big fish if he can touch to one of its point. The coordinates of the oak is **_(0, 0)_**.  

**Input**  
There are **_L, N, K_** in the first line. Farther **_N_** lines goe: coordinate of the chairman 
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7B%28x_%7B1i%7D%2Cy_%7B1i%7D%29%7D) 
and the tail 
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7B%28x_%7B2i%7D%2Cy_%7B2i%7D%29%7D) 
of each of the big fishes. All entrance information are integers. These numbers do not exceed 100 by the module.  

**Output**  
There is a one number - a day on which cat will senses the hunger in the file.

**Solution**  
The main problem is to count the quantity of fishes, which the cat can touch. Let's imagine a fish as a segment with coordinates
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7B%28x_%7B1i%7D%2Cy_%7B1i%7D%29%7D) 
and 
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7B%28x_%7B2i%7D%2Cy_%7B2i%7D%29%7D). 
Therefore the cat can touch the fish if the shortest distination benween point of origin and the segment doesn't exceed **_L_**.  

It's possible in two cases: either distination between point of origin and one of the ends of the segment is less than **_L_** or the base of the perpendicular dropped from the origin to the line containing this segment is less than **_L_** and the base of the perpendicular belongs to the segment.
Using simple mathematical apparatus (mainly by the general equation of the line) we find the amount of fishes, which can be touchd by the cat. Then we divide into the amount of fishes, which the cat eats per day and increase the found number by one. That's the answer.  

**Remark**  
We should avoid division operation to avoid division by zero.
