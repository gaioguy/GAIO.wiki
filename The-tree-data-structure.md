
The core of GAIO is a binary tree for representing the box collections. A GAIO tree is initialized by specifying a rectangle via its center and its radius:
```matlab
center = [0 0]
radius = [1 1]
t = Tree(center, radius)
```
The resulting tree only consists of the root node:
```matlab
>> t.depth
ans =
     0
>> t.boxes(0)
ans =
    0.0000
    0.0000
    1.0000
    1.0000
         0
    1.0000
```
