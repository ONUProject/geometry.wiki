**Statement**

On the sheet of paper in a cell is the broken line with N summits. They lie on the crossings of the lines of the net. All of cells which was crossed by broken line painted out (a cell is considered crossed if it has even one general point with broken line). You have to calculate the quantity of the painted out cells if beginning of the system of coordinates lies on the crossing of the lines of the net and parallel to lines of the net, and a single segment equals the side of cell.

**Input**

There is a natural number **N** – the quantity of the summits of the broken line in the first line. In next **N** lines are two integers, absence is between them. Each of them is co-ordinates each of summits of the broken line. All of numbers do not exceed 100 by the module.

**Output**

You have to write the quantity of the crossed cells.

**[Solution](https://github.com/ONUProject/geometry/blob/master/The%20Cells%20are%20Painted%20out)**

The problem is solved by modeling of the process of painting the cells. Each element of two-dimensional array _field_, initialized with zeros, stands for a cell. In cycle we draw lines between points by changing values of elements. Each time before painting a cell we check if line between points crosses a segment that separates cells to know if we have to paint two or four cells.