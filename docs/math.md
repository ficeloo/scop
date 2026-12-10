# The math behind Scop

[← Back to the README](../README.md#the-math-behind-scop)

Every formula below is copied from the code. Matrices are written in rows, even though they are stored in columns.

| Group | Formula | Code | Origin |
| --- | --- | --- | --- |
| [Vectors and camera](#vectors-and-camera) | length, normalisation, dot and cross product | `Vector3` (`src/math.rs`) | Rewritten (was `cgmath`) |
| | camera frame | `camera_basis` | Mine |
| | view matrix | `look_to_rh`, `look_at_rh` | Rewritten (was `cgmath`) |
| [Matrices](#matrices) | product of two matrices | `impl Mul for Matrix4` | Rewritten (was `cgmath`) |
| | translation | `from_translation` | Rewritten (was `cgmath`) |
| | rotation around an axis | `from_axis_angle` | Rewritten (was `cgmath`) |
| | perspective | `perspective`, `From<PerspectiveFov>` | Rewritten (was `cgmath`) |
| | Vulkan correction | `update_uniform_buffer` | Tutorial |
| [Geometry](#geometry) | Newell normal, projection to 2D | `project_face_2d` | Mine |
| | 2D cross product, convexity, point in triangle | `cross_2d`, `is_convex`, `is_in_triangle` | Mine |
| | bounding box, centre, scale | `compute_bounding_box`, `compute_centroid`, `load_model` | Mine |
| [Texture and shading](#texture-and-shading) | planar UV | `build_vertex` | Mine |
| | box mapping axes | `load_model`, `get_normal_axis_max` | Mine |
| | mip levels | `create_texture_image` | Tutorial |
| | grey shade, `mix` | `shader.frag` | Mine (`mix` is GLSL) |
| [Time and movement](#time-and-movement) | angle, position, orientation, transition | `src/main.rs`, `src/app/render.rs` | Mine |

## Vectors and camera

<p align="center">
  <img src="diagrams/cross-product.svg" alt="Left: the cross product of a and b is perpendicular to both. Right: the camera frame f, s, u at EYE, seen from the side" width="860">
</p>

```math
\lVert v \rVert = \sqrt{x^2 + y^2 + z^2}
\qquad
\hat{v} = \frac{v}{\lVert v \rVert} \;(\text{and } \hat{v} = 0 \text{ if } \lVert v \rVert = 0)
```

```math
a \cdot b = a_x b_x + a_y b_y + a_z b_z
\qquad
a \times b = (a_y b_z - a_z b_y,\; a_z b_x - a_x b_z,\; a_x b_y - a_y b_x)
```

The dot product measures how much two vectors point the same way (`‖a‖ ‖b‖ cos θ`, so `0` when they are perpendicular). The cross product gives a vector perpendicular to both, following the right-hand rule.

Camera frame (`camera_basis(dir, up)`):

```math
f = \widehat{dir} \qquad s = \widehat{f \times up} \qquad u = s \times f
```

`f` is where the camera looks (forward), `s` its right and `u` its up. `u` is the cross product of two perpendicular unit vectors, so its length is already 1.

View matrix (`look_to_rh(eye, dir, up)`; `look_at_rh` calls it with `dir = center − eye`):

```math
V = \begin{pmatrix}
s_x & s_y & s_z & -\,eye \cdot s \\
u_x & u_y & u_z & -\,eye \cdot u \\
-f_x & -f_y & -f_z & eye \cdot f \\
0 & 0 & 0 & 1
\end{pmatrix}
```

Each row is a camera axis, so multiplying a point by them gives its coordinates in the camera's frame. The last column moves the world so that the eye lands at the origin. `−f`, because a right-handed camera looks down its −Z axis.

## Matrices

<p align="center">
  <img src="diagrams/column-major.svg" alt="Matrix4 stores its 4 columns one after the other: 16 floats, the translation in the last column" width="860">
</p>

Product (`impl Mul for Matrix4`): column `j` of `A × B` is `A × (column j of B)`.

The product is not commutative: `T × R` spins the object on itself and then moves it, `R × T` moves it first and then spins it around the world's origin (see [section 4](how-it-works.md#4-from-the-file-to-the-screen-the-matrices)).

<p align="center">
  <img src="diagrams/axis-angle.svg" alt="Rotation of v by an angle theta around a unit axis k, with the Rodrigues formula" width="860">
</p>

Translation (`from_translation(v)`) and rotation of angle θ around a unit axis `(x, y, z)` (`from_axis_angle`), with `c = cos θ`, `s = sin θ`, `t = 1 − c`:

```math
T = \begin{pmatrix}
1 & 0 & 0 & v_x \\
0 & 1 & 0 & v_y \\
0 & 0 & 1 & v_z \\
0 & 0 & 0 & 1
\end{pmatrix}
\qquad
R = \begin{pmatrix}
t x^2 + c & t x y - s z & t x z + s y & 0 \\
t x y + s z & t y^2 + c & t y z - s x & 0 \\
t x z - s y & t y z + s x & t z^2 + c & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
```

A 3×3 matrix can rotate or scale, but always keeps the origin in place: it can't move a point. With a 4th component `w = 1`, the last column adds `v` to the point. `R` is the Rodrigues formula: with the Z axis (`x = y = 0`, `z = 1`), it gives back the classic 2D rotation `(c, −s; s, c)` on X and Y.

<p align="center">
  <img src="diagrams/perspective.svg" alt="Side view of the perspective frustum: two objects of the same height, the far one projects closer to the centre" width="860">
</p>

The perspective matrix has 4 major parameters : `fovy`, `aspect`, `near` and `far`. `fovy` is the vertical field of view, `aspect` is the width/height ratio of the window, `near` is the minimum distance from the camera where things are rendered and `far` is the maximum distance before they stop being rendered.

Perspective (`perspective(fovy, aspect, near, far)`), with `f = cot(fovy / 2)`:

```math
P = \begin{pmatrix}
\frac{f}{aspect} & 0 & 0 & 0 \\
0 & f & 0 & 0 \\
0 & 0 & \frac{far + near}{near - far} & \frac{2 \cdot far \cdot near}{near - far} \\
0 & 0 & -1 & 0
\end{pmatrix}
```

`cot(fovy / 2)` scales Y so that the top edge of the field of view lands on 1. The `−1` on the last row copies `−z` into `w`, so the division by `w` shrinks the far points. X is divided by `aspect` so that a wide window doesn't stretch the picture.

<p align="center">
  <img src="diagrams/vulkan-correction.svg" alt="The correction matrix flips the y axis and maps depth from [-1, 1] to [0, 1]" width="860">
</p>

Vulkan correction (`update_uniform_buffer`), applied as `proj = correction × P`:

```math
C = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & -1 & 0 & 0 \\
0 & 0 & \frac{1}{2} & \frac{1}{2} \\
0 & 0 & 0 & 1
\end{pmatrix}
```

The second row flips Y: Vulkan's Y points down, OpenGL's (and `cgmath`'s) points up. The third row maps the depth from [−1, 1] (OpenGL) to [0, 1] (Vulkan): after the division by `w`, `z' = z / 2 + 1 / 2`.

## Geometry

<p align="center">
  <img src="diagrams/newell.svg" alt="A face that is not flat, its Newell normal, and the same corners projected to 2D by dropping z" width="860">
</p>

Newell normal of a face with vertices `p₀ … pₙ₋₁` (`project_face_2d`), with `pₙ = p₀`:

```math
n_x = \sum_i (y_i - y_{i+1})(z_i + z_{i+1}) \qquad
n_y = \sum_i (z_i - z_{i+1})(x_i + x_{i+1}) \qquad
n_z = \sum_i (x_i - x_{i+1})(y_i + y_{i+1})
```

Projection to 2D: `k` = axis where `|n_k|` is largest. The 2D point is `(p[(k+1) % 3], p[(k+2) % 3])` if `n_k ≥ 0`, otherwise `(p[(k+2) % 3], p[(k+1) % 3])`.

Each component is (twice) the area of the face projected on one plane (YZ, ZX, XY), so the sum gives the "average" plane of the face, even when it isn't flat. When `n_k < 0`, the face is seen from behind: swapping the two axes keeps the corners counterclockwise for `is_convex`, and keeps the texture from being mirrored.

<p align="center">
  <img src="diagrams/cross-2d.svg" alt="The sign of cross(a, b, c): positive when the path turns left, negative when it turns right; three signs tell whether p is inside the triangle" width="860">
</p>

2D tests (`cross_2d`, `is_convex`, `is_in_triangle`):

```math
\text{cross}(a, b, c) = (b_x - a_x)(c_y - a_y) - (b_y - a_y)(c_x - a_x)
```

- `is_convex(a, b, c)`: `cross(a, b, c) > 0`
- `is_in_triangle(p, a, b, c)`: `cross(p, b, c) ≥ 0` and `cross(a, p, c) ≥ 0` and `cross(a, b, p) ≥ 0`

Positive: `a → b → c` turns left (counterclockwise). Negative: it turns right. Zero: the points are aligned. With `≥ 0`, a corner lying on an edge of the ear counts as inside, so the ear is refused: the safe choice.

Centre and scale (`compute_bounding_box`, `compute_centroid`, `load_model`):

```math
centre = \frac{min + max}{2}
\qquad
factor = \frac{TARGET\_SIZE}{\max(max - min)}
\qquad
pos = \big((z - c_z),\, (x - c_x),\, (y - c_y)\big) \times factor
```

The centre of the box doesn't depend on how many vertices sit on each side: a very detailed handle would pull an average towards it. A flat model still has its largest extent above 0; only a single point (all extents at 0) falls back to `factor = 1`.

## Texture and shading

<p align="center">
  <img src="diagrams/planar-uv.svg" alt="Planar projection: the thinnest axis of the bounding box is dropped, the two others become u and v; faces parallel to the dropped axis get stretched" width="860">
</p>

Planar UV (`build_vertex`), with `(y, x)` the two projection axes and `inv_extent = 1 / (max − min)` (or `0` if `max − min ≤ ε`):

```math
u = (p_x - min_x) \cdot inv\_extent_x \cdot ZOOM
\qquad
v = 1 - (p_y - min_y) \cdot inv\_extent_y \cdot ZOOM
```

With `ZOOM = 1`, the `min` corner of the box gets `(u, v) = (0, 1)` and the `max` corner `(1, 0)`. `1 −` for the same reason as the `vt`: the texture's origin is at the top left.

Box mapping (`load_model`), for a triangle `(a, b, c)`:

```math
n = (b - a) \times (c - a)
\qquad
k = \arg\max_i |n_i|
```

The two kept axes follow the same rule as the projection to 2D in [Geometry](#geometry): `((k+1) % 3, (k+2) % 3)` if `n_k ≥ 0`, otherwise swapped. The UV formula is then the planar one, with these two axes.

The largest `|n_i|` is the axis the triangle faces the most, so projecting along it stretches the texture the least. Ear clipping has the same problem (finding the plane where a face is the least squashed), hence the same function.

Mip levels (`create_texture_image`):

```math
mip\_levels = \lfloor \log_2(\max(width, height)) \rfloor + 1
```

Grey shade and transition (`shader.frag`; `mix` is defined by GLSL):

```math
shade = \text{clamp}\left(\frac{\text{mod}(id, 8)}{7},\; 0.1,\; 0.95\right)
\qquad
\text{mix}(a, b, t) = a \cdot (1 - t) + b \cdot t
```

- **Mip levels:** a 1024×1024 texture gets `10 + 1 = 11` levels (1024, 512, …, 1).
- **Shade:** `mod(id, 8) / 7` gives 8 greys from 0 to 1, clamped to 0.1, 0.14, 0.29, 0.43, 0.57, 0.71, 0.86, 0.95: no face is pure black (invisible on the black background) or pure white.
- **Mix:** `t = 0` gives `a` (texture), `t = 1` gives `b` (grey), `t = 0.5` half of each. `mesh_view` goes from 0 to 1 in 0.2 s, so the colour slides instead of jumping.

## Time and movement

`dt` = time since the previous frame.

```math
curr\_angle \mathrel{+}= ang\_vel \cdot dt
\qquad
mesh\_view\_value \mathrel{\pm}= MESH\_VIEW\_SPEED \cdot dt \;\;(\text{clamped to } [0, 1])
```

```math
world\_dir = \widehat{f \cdot dir_x + s \cdot dir_y + u \cdot dir_z}
\qquad
position \mathrel{+}= world\_dir \cdot lin\_vel \cdot dt
```

```math
orientation = orientation \times R(\widehat{axis},\; 50^\circ/s \cdot dt)
```

Without `dt`, every speed would be per frame: the model would move twice as fast on a 144 Hz screen as on a 72 Hz one. With no key held, `dir = 0` and the normalisation returns 0, so nothing moves (and nothing is divided by 0).
