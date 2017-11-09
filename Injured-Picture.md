**Condition of the problem**  
Roman figure **_I_**, which stood on the floor of the room in point with coordinates 
![](http://latex.codecogs.com/gif.latex?%5Cmathit%7Bx_%7B0%7D%2C%20y_%7B0%7D%2C%200%7D) 
and did not endure a relation to answer of problem of "Roman numerals". It flowed on the floor. Just as a bottom part of the Roman figure was fasted hinge, so it stayed at the place without change, but the top part of the Roman figure found oneself in point with coordinates 
![](http://latex.codecogs.com/gif.latex?%5Cmathit%7Bx_%7B1%7D%2C%20y_%7B1%7D%2C%201%7D). In the room stood vertical paper picture. You know coordinates of bottom parts 
![](http://latex.codecogs.com/gif.latex?%5Cmathit%7Bx_%7B2%7D%2C%20y_%7B2%7D%2C%202%7D) 
and 
![](http://latex.codecogs.com/gif.latex?%5Cmathit%7Bx_%7B3%7D%2C%20y_%7B3%7D%2C%203%7D)
and height of picture 
![](http://latex.codecogs.com/gif.latex?H).  

Find the length "tear up of paper" on the picture.  

**Input**  
For input you have 9 numbers
![](http://latex.codecogs.com/gif.latex?x_%7B0%7D%2Cy_%7B0%7D%2Cx_%7B1%7D%2Cy_%7B1%7D%2Cx_%7B2%7D%2Cy_%7B2%7D%2Cx_%7B3%7D%2Cy_%7B3%7D%2C%20H).
All input data is integer numbers, which module not exceeds 
![](http://latex.codecogs.com/gif.latex?10%5E9).  

**Output**  
The program gives you one number. It is value with precision to **_0.001_** which you find.  

**Solution**  
Let's introduce the notation.
**_A_** - base of Roman figure.  
**_B_** - second end of Roman figure.  
**_C_** and **_D_** - coordinates of ends of the bottom base of the picture.  
**_H_** - the height of the picture.

There are several cases which we have to consider.  

**_1._** **_AB_** and **_CD_** lie on one straight line.  
**_1.1_** **_A_** belongs to the **_CD_** segment.  
**_1.1.1_** **_B_** belongs to the **_CD_** segment.  
**_1.1.1.1_** **_AB_** is shorther than **_H_**.  
![](https://vectr.com/cyrillicw/b16WhZPoCl.svg?width=400&height=400&select=b16WhZPoClpage0)  
The searched length is the length of **_OB_**.  
![](http://latex.codecogs.com/gif.latex?OB%20%3D%20%5CPi%20%5Ccdot%20AB)  
**_1.1.1.2_** **_AB_** is longer than **_H_**.  
![](https://vectr.com/cyrillicw/e7DMtarmu5.svg?width=400&height=357.65&select=a74XRbXTl,b1HX0yWbhL,bT6FPRSTK,bgUaT5XtZ,b8MXJGs6a,e3YJcJzmhp,c3TztxsKgA,daysyEDkT,a1xwfCAqWr,j710do2cu6,ddKAthnil&source=selection)  
The searched length is the length of **_PB_**.  
![](http://latex.codecogs.com/gif.latex?PB%20%3D%20OB%20-%20OP%20%3D%20AB%5Cleft%20%28%20%5Cfrac%7B%5CPi%20%7D%7B2%7D%20-%20%5Cangle%20OAP%20%5Cright%20%29%20%3D%20AB%5Cleft%20%28%20%5Cfrac%7B%5CPi%20%7D%7B2%7D%20-%20%5Carccos%5Cleft%20%28%20%5Cfrac%7BAK%7D%7BAP%7D%20%5Cright%20%29%20%5Cright%20%29%20%3D%20AB%5Ccdot%20%5Carcsin%5Cleft%20%28%20%5Cfrac%7BH%7D%7BAB%7D%20%5Cright%20%29)