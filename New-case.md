[Code of the program](https://github.com/ONUProject/geometry/blob/master/New%20case)

**Statement**

The size of the rectangular door **a**, **b** are given, and the size of the cabinet, which is shaped like a cuboid **x**, **y**, **z**. Is it possible to carry through the closet door, if allowed to carry it so that each edge of the cabinet was parallel or perpendicular to each side of the door.

**Input**

Five real numbers **a**, **b**, **x**, **y**, **z** (**0** < **a**, **b**, **x**, **y**, **z** < **10**).

**Output**

Print **1**, if the cabinet can be free carried through the door, and **0** otherwise.

**Solution**

We must find smaller and medium sides of the case. Then if smaller side of the door bigger than smaller side if the case and bigger side of the door bigger than medium side of the case, case can be free carried through the door, else - no.