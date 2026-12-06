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

<!-- TODO(Theo): Vérifie la colonne « Origin ». Puis, sous chaque formule, réponds à son TODO en puces, en français :
     1 à 2 lignes par formule (ce qu'elle calcule, pourquoi elle marche, un petit exemple chiffré si possible).
     C'est ta meilleure révision pour la soutenance. -->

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

<!-- TODO(Theo), 1 à 2 lignes : Que mesure le produit scalaire ? Que donne le produit vectoriel de deux vecteurs (direction, sens) ? -->

Camera frame (`camera_basis(dir, up)`):

```math
f = \widehat{dir} \qquad s = \widehat{f \times up} \qquad u = s \times f
```

<!-- TODO(Theo), 1 à 2 lignes : Que représentent f, s et u ? Pourquoi u n'a-t-il pas besoin d'être normalisé ? -->

View matrix (`look_to_rh(eye, dir, up)`; `look_at_rh` calls it with `dir = center − eye`):

```math
V = \begin{pmatrix}
s_x & s_y & s_z & -\,eye \cdot s \\
u_x & u_y & u_z & -\,eye \cdot u \\
-f_x & -f_y & -f_z & eye \cdot f \\
0 & 0 & 0 & 1
\end{pmatrix}
```

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi les 3 premières lignes sont-elles les axes de la caméra ? À quoi sert la dernière colonne ? Pourquoi −f ? -->

## Matrices

<p align="center">
  <img src="diagrams/column-major.svg" alt="Matrix4 stores its 4 columns one after the other: 16 floats, the translation in the last column" width="860">
</p>

Product (`impl Mul for Matrix4`): column `j` of `A × B` is `A × (column j of B)`.

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi A × B ≠ B × A ? Qu'est-ce que ça change pour T × orientation × R_auto (que se passerait-il si on inversait T et R) ? -->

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

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi faut-il une matrice 4×4 pour une translation (et donc un 4e composant w = 1 pour un point) ?
     Vérifie R avec l'axe Z : retrouves-tu la rotation 2D classique ? (Cette formule s'appelle la formule de Rodrigues.) -->

<p align="center">
  <img src="diagrams/perspective.svg" alt="Side view of the perspective frustum: two objects of the same height, the far one projects closer to the centre" width="860">
</p>

The perspective matrix has 4 major parameters : fovy, aspect, near and far. Fovy is the vertical field of view, aspect is the width/height ratio of the window, near is the minimum distance from the camera where things are rendered and far is the maximum distance before they stop being rendered.

Perspective (`perspective(fovy, aspect, near, far)`), with `f = cot(fovy / 2)`:

```math
P = \begin{pmatrix}
\frac{f}{aspect} & 0 & 0 & 0 \\
0 & f & 0 & 0 \\
0 & 0 & \frac{far + near}{near - far} & \frac{2 \cdot far \cdot near}{near - far} \\
0 & 0 & -1 & 0
\end{pmatrix}
```

<!-- TODO(Theo), 1 à 2 lignes : D'où vient cot(fovy / 2) ? Pourquoi −1 sur la dernière ligne (que devient w) ? Pourquoi diviser par aspect ? -->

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

<!-- TODO(Theo), 1 à 2 lignes : À quoi sert chaque ligne (axe Y de Vulkan, profondeur entre 0 et 1 au lieu de −1 et 1) ? -->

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

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi cette somme donne-t-elle une normale même pour une face non plane ?
     Pourquoi échanger les deux axes quand n_k < 0 ? (indice : texture en miroir, et sens des sommets pour is_convex) -->

<p align="center">
  <img src="diagrams/cross-2d.svg" alt="The sign of cross(a, b, c): positive when the path turns left, negative when it turns right; three signs tell whether p is inside the triangle" width="860">
</p>

2D tests (`cross_2d`, `is_convex`, `is_in_triangle`):

```math
\text{cross}(a, b, c) = (b_x - a_x)(c_y - a_y) - (b_y - a_y)(c_x - a_x)
```

- `is_convex(a, b, c)`: `cross(a, b, c) > 0`
- `is_in_triangle(p, a, b, c)`: `cross(p, b, c) ≥ 0` and `cross(a, p, c) ≥ 0` and `cross(a, b, p) ≥ 0`

<!-- TODO(Theo), 1 à 2 lignes : Que veut dire le signe de cross(a, b, c) ? Pourquoi ≥ 0 (et pas > 0) dans is_in_triangle ? -->

Centre and scale (`compute_bounding_box`, `compute_centroid`, `load_model`):

```math
centre = \frac{min + max}{2}
\qquad
factor = \frac{TARGET\_SIZE}{\max(max - min)}
\qquad
pos = \big((z - c_z),\, (x - c_x),\, (y - c_y)\big) \times factor
```

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi le centre de la boîte et pas la moyenne des sommets ? Que se passe-t-il si le modèle est plat (max − min = 0) ? -->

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

<!-- TODO(Theo), 1 à 2 lignes : Que valent u et v aux coins de la boîte ? Pourquoi « 1 − » devant v (même raison que le 1 − v des vt) ? -->

Box mapping (`load_model`), for a triangle `(a, b, c)`:

```math
n = (b - a) \times (c - a)
\qquad
k = \arg\max_i |n_i|
```

The two kept axes follow the same rule as the projection to 2D in [Geometry](#geometry): `((k+1) % 3, (k+2) % 3)` if `n_k ≥ 0`, otherwise swapped. The UV formula is then the planar one, with these two axes.

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi l'axe du plus grand |n_i| ? Pourquoi réutiliser la même fonction que pour l'ear clipping (get_normal_axis_max) ?
     (L'échange des axes quand n_k < 0 est posé dans Geometry, pas ici.) -->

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

<!-- TODO(Theo), 1 à 2 lignes par formule :
     - mip_levels : combien de niveaux pour une texture 1024×1024 ?
     - shade : quelles sont les 8 valeurs ? Pourquoi clamp entre 0.1 et 0.95 ?
     - mix : que donne mix(a, b, t) pour t = 0, 0.5, 1 ? Pourquoi est-ce une transition « douce » ? -->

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

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi tout multiplier par dt (que se passerait-il sur un écran à 144 Hz sinon) ? Que se passe-t-il si dir = 0 (aucune touche) ? -->
