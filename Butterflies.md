[Code of the programm. Author: Vladislav Samsonov Russia MIPT](https://github.com/ONUProject/geometry/commit/fd4bd5897eab43262cc78fb02e3e00a0044ebe3a)

**Condition of the problem**  
Murzyk with his master liked to walks by the air bullet. Except walks Murzyk yet liked the butterflies. That is why he created own collection of their pictures. For this reason, when he goes for a walk by the air bullet, he always took a camera with itself, but it always was with other lens. That is why he could photograph rectangles with different sizes of **_A x B_**. Murzyk always placed a camera so that on pictures rectangles were represented with sides which were parallel to sides of the flowerbeds. The flowerbeds also had a form of rectangles in which two sides were parallel to buildings of school which always served as one of axis of coordinates.

He chose such moments for photographing of butterflies, when gusts of wind were not and butterflies peacefully took a place on flowers which grew on a flowerbed. A butterfly is considered to be photograph by Murzyk, if his center of mass gets to the picture.

What most quantity of butterflies can Murzik to photograph?  

**Input**  
There are two numbers in the first line. Absence is between them. It is sizes of rectangle which can to photograph Murzyk **_A, B_**. There is quantity of butterflies **_N_** (
![](http://latex.codecogs.com/gif.latex?1%20%5Cleq%20N%20%5Cleq%2010%5E5)
) in the second line. Then **_N_** lines goes with the coordinates of centers of the masses 
![](http://latex.codecogs.com/gif.latex?X_%7Bi%7D%2C%20Y_%7Bi%7D) 
of each of the butterflies. Absence is between them. All of entrance information are not negative integer numbers which do not exceed 
![](http://latex.codecogs.com/gif.latex?10%5E9).  

**Output**  
There is one number which equals to the most quantity of butterflies on a picture.  

**Solution**  
The solution consists of two parts: finding the maximum of butterflies if the photos's width equals **_A_** and its height equals **_B_** and finding the maximum of butterflies if the photos's width equals **_B_** and its height equals **_A_**.
Obviously course of the decision in both cases is equal. So we'll consider the first case. We'll consider butterflies as points and the photo as a rectangle.

We have to look through all vertical strips, which width equals **_A_** and the left side of which contains at least one point from the list. For each strip we'll move our rectangle from the bottom to the top and count the quantity of points which are containes by the rectangle. Instead of usings arrays as a structure, which contains all points which are contained by the rectangle, we'll use a treap. Then instead of counting quantity of points every time we'll just delete and add new points, so current maximum of points for the strip will always be kept in the root of the treap. When we move from one strip to another we'll just delete the left points from the treap. After counting the maximum of points for each strip, we should find maximum of the maximums. This is the maximum for first case.
The maximum of the maximums from first and second cases is the answer.