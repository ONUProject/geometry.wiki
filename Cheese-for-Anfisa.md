[Code of the program](https://github.com/ONUProject/geometry/blob/master/TheCheeseForAnfisa.cpp)  

**Condition of the problem**
The master was making dinner for Anfisa which symbolize 2008 year. He used a special knife which cuts up the cheese on the identical rectangular parallelepipeds with basis like square with the side of **_A_** and the high **_B_**.

But Anfisa liked to use cheese with size less then master did as well as becomes to the lady of year. Anfisa always establishes the cheese strictly vertical and by a square to the table and cuts the offered piece of sweets on two parts. When Anfisa cuts the pieces of cheese the knife always took a place on a diagonal of the square. But Anfisa not always can cut a piece in a half because the plane of blade of the knife formed the dihedral angle of **_Z_** with the plane of basis.

You have find the area **_S_** of the figure which formed by Anfisa when she cuts the piece.

**Input**

Three integers **_A_**, **_B_**, **_Z_**, no more than **_90_**.

**Output**

The area **_S_** of the figure formed by Anfisa when she cuts the piece; print the area with 3 digits after the decimal point.

**Solution**
There are four cases, which we have to consider.


![](http://latex.codecogs.com/gif.latex?1.%5C%2C%20Z%20%3D%200).
In fact cutting is't made, so **_S_** equals **_0_**.

![](http://latex.codecogs.com/gif.latex?2.%5C%2C%20Z%20%3D%2090).
Then the formed figure is the diagonal section of the rectangular parallelepiped.

![](http://latex.codecogs.com/gif.latex?3.%5C%2C%20%5Ccot%20Z%20%5Cgeq%20%5Cfrac%7Ba%5Csqrt%7B2%7D%7D%7B2b%7D).  
![](https://vectr.com/tmp/c1agDNASmi/c1njvAXvgE.svg?width=150&height=150&select=c1njvAXvgEpage0)  
Desired cross section is rectangular triangle **_ABC_**. **_AC = BC_**.  
![](http://latex.codecogs.com/gif.latex?S%20%3D%20AB%20%5Ccdot%20h_%7BAB%7D%20%3D%20%5Cfrac%7Ba%5E%7B2%7D%7D%7B2%5Ccos%20Z%7D)  
4. Else the desired section is a trapeze **_ABCD_**.  
![](https://vectr.com/cyrillicw/aNMlC2khR.svg?width=150.92&height=150.05&select=affE3WWfU,c3iwSxg9xi,coLq2Gi3I,coRawaihB,a1YbnAJBcZ,a2UeWG0P43,cAzaW6Ju2,c4baeyxaYn,h1lkxWAH6B,a2AzHajx6l,bqjTCitVd,apalhMr2R,cqnFbS2Xk,a1LlvzpDNn,c5tNR71pL,a1xmfBw447,d7leSSCM6,a5B6lbFYgc,aaPt2M5ir,f3mfhi6mV3,awQlzAhRW,g1of9AHO9H&source=selection)  
Making some calculating we get, that  
![](http://latex.codecogs.com/gif.latex?S%20%3D%20%5Cfrac%7Bb%5Csqrt%7B2%7D%282a-b%5Ccot%20Z%20%5Ccdot%20%5Csqrt%7B2%7D%29%7D%7B2%5Csin%20Z%7D)