[Code of the program](https://github.com/ONUProject/geometry/blob/master/WaterPipes2.cpp)

**Statement**

In the plan area is depicted **N** cottages, which have known coordinates **X, Y** (**i = 1 .. N**). What is the minimum length should be the total length of water pipes that connects all the houses **N** of the town, directly or through several intermediate houses? 

**Input**

The first line number **N** - the number of houses. The next N lines coordinates cottages **X, Y** (**i = 1 .. N**). All input values are natural numbers not greater than **100**.

**Output**

Single number - the total length of water pipes, rounded to integers.

**Solution**

We solve this problem by **system of disjoint sets**. We make the massif where we keep parents of houses and the struct where we keep three numbers: distance between two houses and house numbers. At first, every house is its own parent. Then we sort this struct in ascending order of distances. Then we go through the structure and try to bridge two houses. We find parent of every house. If two houses have one parent we go ahead. Else one house is given to another as a parent and increase the total length of water pipes by the distance between this two houses.