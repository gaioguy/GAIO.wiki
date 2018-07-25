<script src='https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.5/MathJax.js?config=TeX-MML-AM_CHTML' async></script>

The core of GAIO is a binary tree for representing the box collections. A GAIO tree is initialized by specifying a rectangle in $\mathbb{R}^d$ via its center and its radius:
```matlab
center = [0 0]
radius = [1 1]
t = Tree(center, radius)
```