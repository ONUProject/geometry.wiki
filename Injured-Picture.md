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
**_1.1.2_** **_B_** doesn't belong to the **_CD_** segment.  
**_1.1.2.1_** **_C_** belongs to the **_AB_** segment.  
**_1.1.2.1.1_** **_AB ≤ H_**.  
![](https://vectr.com/cyrillicw/brGLVMzV.svg?width=297.57&height=400&select=a7ha9bsAn,j3hqaS8i5,b19T9M36FW,d1mXO6nHx0,azVMw62q,c26LPAVZYn,aqyPd7vUH,a1yFKKz0ls,a9cucnh4le,a1FQKCtOcL&source=selection)  
The searched length is the length of **_OP_**.  
![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20OP%20%3D%20AB%20*%20%5Cangle%20OAP%20%3D%20AB%20%5Carcsin%5Cleft%20%28%20%5Cfrac%7BAC%7D%7BAB%7D%20%5Cright%20%29).  
**_1.1.2.1.2_** ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cmathbf%7BAB%20%5Cleq%20%5Csqrt%7BAC%5E2%20&plus;%20H%5E2%7D%7D).  
![](https://vectr.com/cyrillicw/a4Xp2ngesP.svg?width=400&height=318.43&select=b3jfkVxY7c,aHXE8wAuw,b9zcfHpGy,a14VisCgaS,bh47s1u39,arZ5WTLBA,ccK3bPlBi,aJBIsn9I2,gktJQRNh0,a1xEAF2JGF,a1cZOaMYQn,b43qYj9vb,b8wY5mvTZl&source=selection)  
The searched length is the length of **_KM_**.  
![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20KM%20%3D%20OB%20-%20OK%20-%20MB%20%3D%20AB%5Cleft%20%28%20%5Cfrac%7B%5CPi%20%7D%7B2%7D%20-%20%5Carccos%5Cfrac%7BH%7D%7BAB%7D%20-%20%5Carccos%20%5Cfrac%7BAC%7D%7BAB%7D%20%5Cright%20%29%20%3D%20AB%5Cleft%20%28%20%5Carcsin%5Cfrac%7BH%7D%7BAB%7D%20-%20%5Carccos%20%5Cfrac%7BAC%7D%7BAB%7D%20%5Cright%20%29).  
**_1.1.2.1_** **_D_** belongs to the **_AB_** segment.  
This case is similar to the previous one.
The only difference is that we have to use **_AD_** segment instead of **_AC_** in formulas.

**_1.2_** **_A_** belongs to the **_CD_** segment.  
Instead of considering two cases: point **_A_** lies behind point **_C_** or behind point **_D_** we can find the minimum of distances between points **_A_** and **_C_** points **_A_** and **_D_** and work with the minimum because actually these two cases are equal.  
**_a = min(AC, AD)_**.  
**_1.2.1_** ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20AB%20%3C%20%5Csqrt%7Ba%5E2%20&plus;%20H%5E2%7D).  
![](https://vectr.com/cyrillicw/b3eB4pVHn4.svg?width=400&height=537.68&select=bQjp0Xo5N,d1iLMENxdi,bASMrleio,a16SQOTk3M,e3V4HlctoP,a1NFw3Z799,aKm2GJTlg,b2ZiryoI4J,a36DMM9E4,k4cCShtu9p,d248y6zBX&source=selection)  
The searched length is the length of **_PB_**.  
![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20PB%20%3D%20AB%20%5Ccdot%20%5Carccos%5Cangle%20PAC%20%3D%20AB%20%5Ccdot%20%5Carccos%5Cfrac%7Ba%7D%7BAB%7D)  
**_1.2.1_** ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20AB%20%5Cgeq%20%5Csqrt%7Ba%5E2%20&plus;%20H%5E2%7D)  
![](https://vectr.com/cyrillicw/d17NHXN792.svg?width=400&height=318.43&select=byWo7rXQF,a39KrBFDTG,a4D4y39mb,d79CZcdPp,d1E1G49r7u,aINIrZNSx,bNlqDUqP,a1MJGkYvin,dIBYvU1rD,anwfJLXeJ&source=selection)  
The searched length is the length of **_PB_**.  
![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20PB%20%3D%20AB%20%5Ccdot%20%5Carcsin%5Cangle%20PAC%20%3D%20AB%20%5Ccdot%20%5Carcsin%5Cfrac%7Ba%7D%7BAB%7D)  
**_1.3_** **_A_** and **_B_** don't belong to **_CD_**.
Instead of considering two cases: point **_A_** lies behind point **_C_** or behind point **_D_** we can find the maximum of distances between points **_A_** and **_C_** points **_A_** and **_D_** and work with the maximim because actually these two cases are equal.  
**_a = max(AC, AD)_**.  
1.3.1 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20AB%20%3C%20%5Csqrt%7Ba%5E2%20&plus;%20H%5E2%7D)  
![](https://vectr.com/cyrillicw/d37yFJWDmA.svg?width=400&height=387.61&select=bnGsCzHrh,aQS8jjbLL,a1JIZ5AEnY,cRr6Qa5dR,a28CYuKDQA,a5zWRiEva,a8s0CtoIzP,fk5Hz6Wc1,aDCXtZLLZ,e3n45ffQB,a28Uo5iW5Y,dfattg1FI&source=selection)  
The searched length is the length of **_PK_**.  
![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20PK%20%3D%20AB%20%5Ccdot%20%5Cleft%20%28%20%5Carcsin%20%5Cfrac%7BH%7D%7BAB%7D%20-%20arccos%20%5Cfrac%7Ba%7D%7BAB%7D%5Cright%20%29).  

**_2._** **_AB_** and **_CD_** don't lie on the same straight line.  
**_2.1_** **_AB_** intersects **_CD_**.  
![](https://vectr.com/cyrillicw/dy3XeXDGD.svg?width=400&height=398.78&select=a8hdvDbevL,c33WycOM3P,aRO23SM5L,heQskODV,a22AsL5ZYL,e43sirJnFc,a1cOdjUbJR,d5o5HcR25A,a1ynAtgLc6,a1eU7TWww,a3vFwi788y&source=selection).  
Then the searched length is minimum between **_H_** and **_KT_**.  

**In all other cases the searched length equal zero.**