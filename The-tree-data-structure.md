
The core of GAIO is a binary tree for representing the box collections. A GAIO tree is initialized by specifying a rectangle via its center and its radius:
```matlab
center = [0 0]
radius = [2 2]
tree = Tree(center, radius)
```
The resulting tree only consists of the root node:
```matlab
>> tree.depth
ans =
     0
>> depth = 0
>> tree.count(depth)
ans =
     1
```
The `count` method returns the number of nodes on the specified `depth`of the tree.  `depth = -1` will return the number of leaves of the tree. In this case, since the tree only consists of the root node, this would give the same result:
```matlab
>> tree.count(-1)
ans =
     1
```
### boxplot
You can visualize the boxes on a certain `depth` in 2D or 3D with `boxplot2`/`boxplot3`:
```matlab
>> boxplot2(t)
```
<img src="https://github.com/gaioguy/GAIO/blob/master/doc/boxplot_1.png" width="600px"/>
Since the tree only contains the root node, only a single box is shown. You can also output the boxes in matrix form:
```matlab
>> b = tree.boxes(0)
ans =
     0
     0
     2
     2
     0
     1
```
Each column of the matrix `b` corresponds to one box, with the first d entries specifying the center (here [0 0]), the next d entries the radius (here [2 2]), the next entry some flags (here 0) and the last entry some additional information (largely unused).
