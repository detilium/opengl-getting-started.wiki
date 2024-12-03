Transformation consists of 3 terms:
- Scale
- Rotation
- Translation

Before we can understand how to scale, rotate and translate a vertex, we first need to understand matrix mathematics.

## Matrix mathematics
The most simple form of a matrix, is the identity matrix. An identity matrix has all its values along the diagonal, set to `1` and an identity matrix does not alter our vertex in any way during matrix multiplication. An identity matrix has the following form:

```
1, 0, 0, 0
0, 1, 0, 0
0, 0, 1, 0
0, 0, 0, 1
```

Consider the following vector:

```
1,
2,
3,
4
```

If we were to perform matrix multiplication with the given vector, we would first multiple all values of the matrix' first row (`1, 0, 0, 0`) with the first column of the vector (in reality we only have 1 column in the vector, and 4 rows), which would result in the following math:

```
[1*1, 2*0, 3*0, 4*0]
```

This could also be displayed as 

```
[x*1, y*2, z*2, w*0]
```

and this ultimately gives us: `x*1`

## Scale
Scale defines 