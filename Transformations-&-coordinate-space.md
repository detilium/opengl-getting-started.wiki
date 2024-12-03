# Coordinate systems
When we talk about coordinate systems in the  terms of OpenGL, there are 5 coordinate systems defined:
1. Local space (or object space)
2. World space
3. View space (or eye space)
4. Clip space
5. Screen space

To convert between the different systems, we use transformation matrices. There are 3 primary transformation matrices that define the borders:
1. model
2. view
3. projection

![107613437-ab973700-6c8b-11eb-99a8-d08c99fc0d73](https://github.com/user-attachments/assets/1e4db837-ce30-4e20-ba07-ca6e44297767)

## Local space
Local space is the coordinate space that is local to the object, where your object begins in. All models created in a 3D model application (such as Blender) will most likely have their origin at `(0, 0, 0)`. Al the vertices that define the model are therefore in local space - they're all local to the object.

## World space
World space defines the bigger scale of a world. If all 3D models are directly imported into a game world, they'd most likely be stacked inside one another unless moved around _relative to the world coordinate space_. This is where the **model matrix** comes in handy.

The model matrix is a transformation matrix that translates (moves), scales and rotates objects to place it in the world at a location/orientation they belong to.

## View space
The view space is commonly referred to as the camera of OpenGL and is often referred to as _camera space_ or _eye space_. The view space is therefore the space as seen from the camera's point of view. Converting a vertex from world space to view space is done using the **view matrix**.

## Clip space
OpenGL automatically discard vertices that fall outside of its expected coordinate range of `-1.0` and `1.0`. This is also known as _clipping_. The transform vertex coordinates from view space to clip space, a **projection matrix** is used.

# Transformations
The model matrix defines how we go from local space to world space

Transformation consists of 3 terms:
- Scale
- Rotation
- Translation

Before we can understand how to scale, rotate and translate a vertex, we first need to understand matrix mathematics.

## Matrix mathematics
The most simple form of a matrix, is the identity matrix. An identity matrix has all its values along the diagonal, set to `1` and an identity matrix does not alter our vertex in any way during matrix multiplication. An identity matrix has the following form:

$`\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}`$

Consider the following vector:

$`\begin{bmatrix}
1 \\
2 \\
3 \\
1
\end{bmatrix}`$

If we were to perform matrix multiplication with the given vector, we would first multiple all values of the matrix' first row (`1, 0, 0, 0`) with the first column of the vector (in reality we only have 1 column in the vector, and 4 rows), which would result in the following math:

$`\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix} *
\begin{pmatrix}
1 \\
2 \\
3 \\
1
\end{pmatrix} =
\begin{pmatrix}
1 \\
2 \\
3 \\
1
\end{pmatrix}`$

## Transformation matrices
### Scale matrix
$`\begin{bmatrix}
S_x & 0 & 0 & 0 \\
0 & S_y & 0 & 0 \\
0 & 0 & S_z & 0 \\
0 & 0 & 0 & 1
\end{bmatrix} *
\begin{pmatrix}
x \\
y \\
z \\
1
\end{pmatrix} =
\begin{pmatrix}
S_x * x \\
S_y * y \\
S_z * z \\
1
\end{pmatrix}`$

### Rotation matrix

_Rotation around the X-axis:_

$`
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & \cos\theta & -\sin\theta & 0 \\
0 & \sin\theta & \cos\theta & 0 \\
0 & 0 & 0 & 1
\end{bmatrix} *
\begin{pmatrix}
x \\
y \\
z \\
1
\end{pmatrix} =
\begin{pmatrix}
x \\
\cos\theta * y - \sin\theta * z \\
\sin\theta * y + \cos\theta * z \\
1
\end{pmatrix}
`$

_Rotation around the Y-axis:_

$`
\begin{bmatrix}
\cos\theta & 0 & \sin\theta & 0 \\
0 & 1 & 0 & 0 \\
-\sin\theta & 0 & \cos\theta & 0 \\
0 & 0 & 0 & 1
\end{bmatrix} *
\begin{pmatrix}
x \\
y \\
z \\
1
\end{pmatrix} =
\begin{pmatrix}
\cos\theta * x + \sin\theta * z \\
y \\
-\sin\theta * x + \cos\theta * z \\
1
\end{pmatrix}
`$

_Rotation around the Z-axis:_

$`
\begin{bmatrix}
\cos\theta & \sin\theta & 0 & 0 \\
\sin\theta & \cos\theta & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{bmatrix} *
\begin{pmatrix}
x \\
y \\
z \\
1
\end{pmatrix} =
\begin{pmatrix}
\cos\theta * x - \sin\theta * y \\
\sin\theta * x + \cos\theta * y \\
z \\
1
\end{pmatrix}
`$

### Translation matrix
$`\begin{bmatrix}
1 & 0 & 0 & T_x \\
0 & 1 & 0 & T_y \\
0 & 0 & 1 & T_z \\
0 & 0 & 0 & 1
\end{bmatrix} *
\begin{pmatrix}
x \\
y \\
z \\
1
\end{pmatrix} =
\begin{pmatrix}
x + T_x \\
y + T_y \\
z + T_z \\
1
\end{pmatrix}`$

## Applying transformations
Its important to note that matrix multiplication is not commutative, which basically means their order is important. When multiplying matrices the right-most matrix is first multiplied with the vector so the multiplication should be read from right to left.

Because of this, the correct order should be:
1. Scaling
2. Rotation
3. Translation

The correct operation would then be: `model = scaling * rotation * translation;`