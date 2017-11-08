[Code of the program](https://github.com/ONUProject/geometry/blob/master/TwoCircles.cpp)  

**Condition of the problem**  
How many points in common two given circles have?  

**_Input_**  
Six numbers 
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7Bx_%7B1%7D%2C%20y_%7B1%7D%2C%20x_%7B2%7D%2C%20y_%7B2%7D%2C%20r_%7B1%7D%2C%20r_%7B2%7D%7D), 
where 
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7Bx_%7B1%7D%2C%20y_%7B1%7D%2C%20x_%7B2%7D%2C%20y_%7B2%7D%7D) 
are the coordinates of the centers of the circles,
![](http://latex.codecogs.com/gif.latex?%5Cmathbf%7Br_%7B1%7D%2C%20r_%7B2%7D%7D) are its radii.

**_Output_**  
The number of common points for two circles: **_0_**, **_1_** or **_2_**. Print **_-1_** if circles have a lot of common points.  

**_Solution_**  
**Case 1.** The circles **have a lot of common points**. It's possible if the circles have a common centre and their radii are equal.  
**Case 2.** The circles **have no common points**. It's possible if the distination benween the circles' centres exceeds the sum of their radii or the distination is less than difference between the radii (it's possible if one of circles is located inside of another).  
**Case 3.** The circles **have one common point**. It's possible if the circles have an internal or external touch.  
**Case 4.** The circles **have two common points**. It's possible in all other cases.