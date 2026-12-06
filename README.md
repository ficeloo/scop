*This project has been created as part of the 42 curriculum by tcros.*

<!-- GUIDE DE RÉDACTION (à supprimer quand tout est écrit)

Qui écrit quoi :
  - Claude a fourni la structure, les figures (docs/diagrams, avec de courtes explications) et les faits tirés du code
    (valeurs, tableaux, formules recopiées du code, noms de fichiers).
  - Toutes les explications (le « comment ça marche » et le « pourquoi ») sont à toi : ce sont les TODO(Theo).

Comment remplir un TODO(Theo) (méthode depuis le 2026-11-16) :
  1. Réponds aux questions DANS le commentaire du TODO, en puces, en français, sans soigner le style.
     Une réponse courte suffit, mais chaque question doit avoir sa réponse : c'est là que tu apprends.
  2. Dis à Claude « TODO X rempli ». Claude vérifie le fond, signale les vraies erreurs,
     puis écrit le texte anglais à partir de TES idées (rien d'autre), et supprime le TODO.
  Taille attendue du texte final :
  - « How it works » : UN paragraphe par section (3 à 6 lignes).
  - « The math behind Scop » : 1 à 2 lignes sous chaque formule.
  - « Technical choices » : une ligne de tableau par choix.
  - « Bugs & lessons learned » : une ligne « Lesson » par bug.

Deux niveaux de lecture :
  - Description, Instructions, Features : pour quelqu'un qui n'a jamais fait de 3D.
    Aucun nom de fonction, aucun mot technique qui ne soit pas dans « Words to know ».
  - Technical overview : pour un dev ou un correcteur. Noms du code autorisés, entre `backticks`.

Pour que ce soit digeste :
  - Une idée par paragraphe, 3 à 5 lignes maximum.
  - Phrases courtes (environ 20 mots). Si tu reprends ton souffle en la lisant à voix haute, coupe-la.
  - Voix active : « le parser lit chaque ligne » plutôt que « chaque ligne est lue ».
  - Le pourquoi d'abord, le comment ensuite.
  - Sous chaque schéma : une phrase qui dit quoi regarder, puis le détail.
  - Un exemple concret vaut mieux qu'une définition (teapot.obj, le « L » de concave_test.obj…).
  - La Description doit se lire en 5 minutes : environ 400 à 600 mots en tout.
-->

<div align="center">

<img src="docs/images/banner.svg" alt="Scop" width="900">

****
**Home-made introduction to graphical modelling, made on the Vulkan API with Rust**

[![Rust](https://img.shields.io/badge/Rust-edition%202024-orange?logo=rust)](https://rust-lang.org/)
[![Vulkan](https://img.shields.io/badge/API-Vulkan-AC162C?logo=vulkan)](https://vulkan.org/)
[![42](https://img.shields.io/badge/42-graphics%20branch-000000)](https://www.42network.org/)

</div>

> [!TIP]
> **How to read this README**
>
> - **In 5 minutes, no 3D knowledge needed:** [Description](#description), then [Instructions](#instructions) and [Features](#features).
> - **In depth:** [Technical overview](#technical-overview): how the code works, the math, the choices I made and the bugs I met.

## Table of contents

- [Description](#description): Scop in 5 minutes
- [Instructions](#instructions): quick start, controls, prerequisites
- [Features](#features): mandatory part, bonus, extras
- [Technical overview](#technical-overview)
  - [Built on the vulkanalia tutorial](#built-on-the-vulkanalia-tutorial)
  - [How it works](docs/how-it-works.md):  
    [1. Data pipeline](docs/how-it-works.md#1-the-data-pipeline)  
    [2. OBJ parser](docs/how-it-works.md#2-the-obj-parser)  
    [3. Triangulation](docs/how-it-works.md#3-triangulation-fan-then-ear-clipping)  
    [4. Matrices](docs/how-it-works.md#4-from-the-file-to-the-screen-the-matrices)  
    [5. Vulkan objects](docs/how-it-works.md#5-vulkan-objects-and-their-lifecycle)  
    [6. One frame](docs/how-it-works.md#6-rendering-one-frame)  
    [7. Shaders](docs/how-it-works.md#7-shaders-and-push-constants)  
    [8. Textures](docs/how-it-works.md#8-textures-and-uv-coordinates)  
    [9. Keyboard](docs/how-it-works.md#9-keyboard-input-movement-and-rotation)  
    [10. Depth buffer and MSAA](docs/how-it-works.md#10-hiding-faces-and-smoothing-edges-depth-buffer-and-msaa)  
  - [The math behind Scop](#the-math-behind-scop)
  - [Technical choices](#technical-choices)
  - [Bugs & lessons learned](#bugs--lessons-learned)
  - [Project structure](#project-structure)
  - [Known limitations / future work](#known-limitations--future-work)
- [Resources](#resources): references, AI usage

****

## Description

> [!NOTE]
> ⏱️ **Scop in 5 minutes.** No 3D knowledge needed: every technical word is in [Words to know](#words-to-know).

### What is Scop

Scop is the first graphics project after the core curriculum at École 42.

In this project, we build an application from scratch that displays a 3D object in a window, rotates it, and moves it along all axes.  
I chose Vulkan over OpenGL for this project because this API allows for a great deal of flexibility in configuration—and therefore optimization—which is essential in video game development.  
This choice came at the cost of numerous lines of configuration code (~1,200 lines with Vulkan versus ~30 for OpenGL for the same result) but gave me a much more comprehensive understanding of CPU/GPU interaction in modeling calculations.

The Vulkan setup was completed by following Kyles Meyes’ tutorial on vulkanalia (see the section [Built on the vulkanalia tutorial](#built-on-the-vulkanalia-tutorial)).

### What you see

| Grey view | Textured view |
| :---: | :---: |
| ![42 logo, grey faces](docs/images/42_grey.png) | ![42 logo, textured](docs/images/42_textured.png) |
| **Transition grey ↔ texture** | **Utah teapot** |
| ![Transition grey ↔ texture](docs/images/transition.webp) | ![Teapot](docs/images/teapot.png) |

### How it works, in 6 steps

<p align="center">
  <img src="docs/diagrams/six-steps.svg" alt="Scop in 6 steps: read the .obj file, cut faces into triangles, send them to the GPU once; then every frame: place the object, colour every pixel, show the image" width="860">
</p>

- **Step 1:**
We need to read the .obj file, as specified in the subject. To do this, we examine each line and create a list of corner points (called **Vertices**) and **Faces**.

- **Step 2:**
Next, we need to divide these **Faces** into **Triangles** so that the **GPU** can render our model. Triangulation is necessary because the **GPU** cannot render anything other than **Triangles**. We then prepare to apply the **Texture**. If the .obj file contains **UV coordinates**, each **Vertex** already knows which location on the **Texture** it corresponds to. Otherwise, we calculate them by projection, based on the **Normal** of each **Triangle**.

- **Step 3:**
All of the object’s **Triangles** are then sent to the **GPU** so that it keeps them in memory and does not need them again.

*Here, we separate the one-time steps from those performed on every **Frame**. This is necessary to render a moving, textured object in real time. This prevents the file from being re-read unnecessarily, avoiding redundant calculations on the CPU.*

- **Step 4:**
We then assign a transformation **Matrix** to our model, which defines its rotation and position in space. It also undergoes a **Perspective** transformation that makes it appear smaller depending on its distance.

- **Step 5:**
The **GPU** then colors each pixel of the object using the **Shader**. For each pixel, it reads the **Texture** at the location specified by the **UV coordinates**, or selects a shade of grey specific to each **Triangle**, depending on the selected view. The transition from one view to another is smooth, achieved by gradually blending the two colors.

- **Step 6:**
The newly created image is then placed in a **Swapchain** and rendered directly to the window. The **Swapchain** allows for a seamless transition from one **Frame** to the next without losing the image being rendered, enabling the **GPU** to render the next one; thus, the displayed image is always complete.

*Et voilà !*  
Our exquisite model is rendered in real time before your beautiful eyes !

### Words to know

#### The object

**Vertex :**
A Vertex is defined as a corner of the model you want to render. In my Scop, it contains 2 things : position and texture coordinates (UV coordinates).

**Face :**
A Face is a polygon made of vertices and it is retrieved from the .obj. Unlike a triangle, it can have more than 3 vertices.

**Triangle :**
Triangles are the building blocks of 3D modelling. Nowadays GPUs are optimized for rendering triangles because of their simplicity.

**Mesh :**
A polygon mesh is a collection of vertices and faces that defines the shape of an object's surface. Accordingly, a mesh represents only the surface hence the "hollowness" of the meshes.

**Normal :**
In geometry, the normal is the perpendicular vector of a surface. In scop, normals are used for knowing the orientation of a face, but also to apply a texture.

#### Painting it

**Texture :**
A texture is simply a grid of numbers stored in the GPU's memory. It tells what colors are in the grid by storing Red, Green, Blue and Alpha channels (RGBA) per pixel.

**UV coordinates :**
To tell how a Texture must be applied on a Triangle, the GPU needs coordinates, which are called UV coordinates. They are a position on the image, hence the U and V instead of X and Y, which are used for world coordinates.

**Shader :**
A shader is a program executed by the GPU. We compile 2 distinct shaders : shader.vert, which computes the position of a vertex, and shader.frag, which computes how a pixel will be rendered.

#### Placing it

**Matrix :**
In mathematics, a matrix is simply a grid composed of numbers. In scop, and in 3D modelling in general, it can tell the position, the rotation, the scale or to project a perspective of an object in the world.

**Perspective :**
To give an object the impression of distance with the camera that perceives it, we introduce the perspective matrix.

#### Showing it

**GPU :**
GPU, also known as Graphics Processing Unit, is a hardware component specialized in the computing and rendering of images, videos and animations. Instead of processing instructions mostly sequentially like the CPU does, a GPU is able to compute thousands of operations simultaneously.

**Vulkan :**
Vulkan is an API (Application Programming Interface) that communicates directly with the GPU to render 3D models. Whereas OpenGL is a high level API that does a lot of work for you, Vulkan lets the developer tweak every parameter to allow optimizations and adjustments per project.

**Frame :**
A frame is one image rendered to the screen. Scop displays on average 60 frames per second (FPS) but this value varies with the refresh rate of your screen.

**Swapchain :**
The swapchain is essentially a queue of images that are waiting to be presented on the screen. The swapchain makes sure that an image is fully rendered before displaying it on the screen.

### Why this README

This project is my first foray into 3D development. Using Vulkan is a long-term endeavour, and many of the concepts needed to fully understand how Scop works can sometimes be difficult to grasp. As well as providing a detailed account of Scop’s development, this README helps me to fully understand the code and the mechanisms behind this project. I was able to complete this project by following Kyle Mayes’ tutorial, and it was by adding my personal touches and writing this README that I came to understand the project in depth.

****

## Instructions

### Quick start

```sh
make deps            # check (and install if possible) the dependencies
make MODE=release    # build the optimised binary ./scop
./scop               # run it from the repository root
```

Scop opens `resources/model/42.obj`. `Enter` opens another model, `M` switches to the texture, `Escape` quits.

### Controls

Keys are read by their **physical position**, named after a QWERTY layout.

**Hold a key** (several at once is fine):

| Key | Action |
| --- | --- |
| `W` / `S` | Move the model along the camera's forward axis (`W`: −forward, `S`: +forward) |
| `A` / `D` | Move the model along the camera's right axis (`A`: +right, `D`: −right) |
| `E` / `Q` | Move the model along the camera's up axis (`E`: +up, `Q`: −up) |
| `Left Shift` | Movement speed ×2 |
| `U` / `O` | Rotate the model around its own X axis |
| `I` / `K` | Rotate the model around its own Y axis |
| `L` / `J` | Rotate the model around its own Z axis |

**Press a key** (one action per press):

| Key | Action |
| --- | --- |
| `M` | Grey view ↔ textured view. Scop starts in grey view. |
| `←` / `→` | Previous / next texture from `resources/texture/` (textured view only) |
| `N` | Planar projection ↔ box mapping for the generated texture coordinates. Scop starts in box mode |
| `1` / `2` / `3` | Change the projection axes of the generated texture coordinates (planar mode only) |
| `Enter` | Open another `.obj` model |
| `=` / `-` | Automatic rotation speed: `=` −15°/s, `-` +15°/s (limited to ±720°/s) |
| `0` | Stop the automatic rotation |
| `Escape` | Quit (closing the window also quits) |

### Prerequisites

| What | Required? | Notes |
| --- | --- | --- |
| Rust toolchain (`cargo`) | Yes | Rust 1.85 or newer (`edition = "2024"`). `make deps` installs it with rustup if missing. |
| Vulkan loader (`libvulkan.so.1`) and a Vulkan GPU driver | Yes | Checked by `make deps`. |
| GPU features `samplerAnisotropy` and `geometryShader` | Yes | Requested when the logical device is created. |
| Validation layers (`VK_LAYER_KHRONOS_validation`) | Only for `MODE=dev` | Without them, a debug build stops with `Validation layer requested but not supported.` |
| `glslc` (shader compiler) | No | Without it, the committed `shaders/*.spv` are used. |

### Build options

```sh
make                       # debug build, validation layers on: target/debug/scop
make run                   # build and run in one step (debug by default)
RUST_LOG=info make run     # also print the log messages (validation layers, chosen GPU…)
```

The program takes no command-line argument: it always starts on `resources/model/42.obj` (`DEFAULT_MODEL` in `src/app.rs`). Paths to `resources/` are relative: run it from the repository root.

<details>
<summary><b>All Makefile rules</b></summary>

All rules accept `MODE=dev` (default) or `MODE=release`.

| Rule | What it does |
| --- | --- |
| `make` / `make all` | Compiles the shaders and the project. With `MODE=release`, also copies the binary to `./scop`. |
| `make scop` | Compiles and copies the binary to `./scop`. |
| `make build` | Compiles the shaders and the project, without copying the binary. |
| `make compile-shaders` | Runs `shaders/compile.sh` only. |
| `make run` | Compiles the shaders, then `cargo run`. |
| `make test` | `cargo test`. |
| `make clippy` | `cargo clippy` with warnings treated as errors. |
| `make fix` | `cargo clippy --fix` after a `[y/N]` confirmation. |
| `make deps` | Checks `cargo` (installs rustup if missing), `glslc` (warning only), the Vulkan loader (error if missing) and the validation layers (warning only). |
| `make help` | Prints the list of rules. |
| `make clean` | `cargo clean`. |
| `make fclean` | `clean` + removes `./scop`. |
| `make re` | `fclean` then `all`. |

</details>

****

## Features

### Mandatory part

- **Home-made `.obj` loader**: Retrieves the information from `.obj` files (positions, UVs, normals, faces, negative indices) and builds a model the program can read, or stops with an error giving the malformed line number.
- **Perspective 3D view**: Handles the perspective of the loaded model by making it appear bigger or smaller based on the camera-to-object distance, and a depth buffer hides the faces that are behind others.
- **Rotation around the object's centre**: The object rotates around its own center, computed as the center of its bounding box, and spins automatically around one axis (Z).
- **Translation on the 3 axes, both ways**: The object can also move by translation on 3 axes : X, Y and Z, using the appropriate keys.
- **Faces in shades of grey**: Each triangle gets one of 8 shades of grey, picked from its index (`gl_PrimitiveID`).
- **Texture toggle with a smooth transition (`M`)**: By using the `mix` function, we create a smooth transition when toggling the texture, which takes about 0.2 second in Scop.
- **Home-made `.ppm` texture loader**: I used `.ppm` files for their simplicity. Only P6 `.ppm` files are accepted.
- **Generated texture coordinates**: When an `.obj` file doesn't explicitly give its texture coordinates, I generate them with a planar projection.
- **Home-made math library**: Vectors, 4×4 matrices, perspective, look-at and rotation around an axis. Most of it comes from the cgmath source code, tweaked to be in line with what Scop needs.

### Bonus

- **Ear clipping triangulation**: To render concave or non-coplanar `.obj` faces, I use Newell's normal to flatten each face in 2D, then find an "ear": 3 consecutive vertices forming a convex angle (< 180°) with no other vertex inside their triangle. I clip it and do it again until only 3 vertices are left. Unlike a simple fan, it works on concave faces. If no ear is found, it falls back to a fan.
- **Box mapping**: To avoid texture stretching when the `.obj` has no UVs, I used box mapping. Instead of projecting the texture along a single axis, each triangle is textured along the axis its normal points to the most, so the texture looks right in every direction (toggle with `N`).

### Extras

<details>
<summary><b>10 features added on top of the subject</b></summary>

- **File picker (`Enter`)**: Thanks to the `rfd` crate, Scop can load a new `.obj` file without changing any code or restarting the program.
- **Texture switching (`←` / `→`)**: The arrow keys cycle through every `.ppm` file in `resources/texture/`. Only the texture is reloaded, not the model.
- **Choice of the UV projection axes (`1`, `2`, `3`)**: In planar projection, you can choose along which of the 3 main axes (X, Y or Z) the texture is projected.
- **Texture repetition**: When a UV coordinate goes outside [0, 1], the texture repeats itself on the model instead of stretching its edges.
- **Adjustable rotation speed (`=` / `-` / `0`)**: The rotation speed changes by steps of 15°/s, up to 720°/s in both directions, and the `0` key stops the rotation.
- **Sprint (`Left Shift`)**: I added a sprint key that doubles the movement speed, for easier manipulation and visualization.
- **Camera-relative movement**: The movement is always relative to the camera (forward, right, up), so the keys keep the same meaning whatever the camera looks at.
- **MSAA**: Multisample anti-aliasing smooths the jagged edges of the model, using the highest sample count the GPU supports.
- **Mipmaps**: Mipmapping pre-computes smaller copies of the texture on the GPU, so a far or small object is drawn without flickering (aliasing).
- **Window resize and minimisation**: You can resize the window freely without visual artifacts: the swapchain is recreated at each resize, and rendering pauses while the window is minimized.

</details>

****

## Technical overview

> [!NOTE]
> This part follows the code, file by file. It uses the words of [Words to know](#words-to-know) and the names from the code (`written like this`).

### Built on the vulkanalia tutorial

The Vulkan part of Scop comes from the [Vulkan Tutorial (Rust) by Kyle Mayes](https://kylemayes.github.io/vulkanalia/), chapters 1 to 37. The table below shows where each part of the project comes from.

| Part of the project | Origin | Files |
| --- | --- | --- |
| Window and event loop (`winit`) | Tutorial | `src/main.rs` |
| Vulkan setup: instance, validation, device, swapchain, render pass, pipeline, framebuffers, command buffers, synchronisation | Tutorial, then fixed (see [bugs 3 to 9](#memory)) | `src/app.rs`, `src/vulkan/` |
| Vertex and index buffers, uniform buffers, descriptor sets, depth buffer, textures, swapchain recreation | Tutorial | `src/vulkan/` |
| Mipmaps, MSAA, push constants, secondary command buffers | Tutorial (optional chapters) | `src/vulkan/`, `src/app/render.rs` |
| Math library | Rewritten: the tutorial uses the `cgmath` crate, forbidden by the subject | `src/math.rs` |
| OBJ parser | Rewritten: the tutorial uses the `tobj` crate | `src/obj.rs` |
| Texture loader | Rewritten: the tutorial uses the `png` crate | `src/ppm.rs` |
| Shaders | Tutorial, extended (grey faces, transition) | `shaders/` |
| Ear clipping triangulation | Mine | `src/obj.rs` |
| Centring, scaling and axis reordering of the model | Mine | `src/model.rs` |
| Generated texture coordinates: planar projection, then box mapping | Mine | `src/model.rs`, `src/obj.rs` |
| Keyboard movement and rotation | Mine | `src/key.rs`, `src/main.rs`, `src/app/render.rs` |
| Grey faces and grey ↔ texture transition | Mine | `shaders/shader.frag`, `src/app/render.rs` |
| File picker, texture switching | Mine | `src/key.rs` |
| Makefile, `shaders/compile.sh` | Mine (with AI help, see [AI usage](#ai-usage)) | `Makefile`, `shaders/compile.sh` |

This tutorial was a tremendous help: if you are following my README to understand how Vulkan works in Rust, do me a favour and go check out Kyle Mayes's one first.  
Unfortunately (or fortunately), this tutorial doesn't do everything the Scop project asks for, so I had to figure out some parts on my own, like parsing a `.obj` file, which, believe it or not, helped me a lot to understand how a model is rendered on the screen.

### How it works

The code explained step by step, from the `.obj` file to the pixels on the screen, in 10 sections: [docs/how-it-works.md](docs/how-it-works.md).

### The math behind Scop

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

#### Vectors and camera

<p align="center">
  <img src="docs/diagrams/cross-product.svg" alt="Left: the cross product of a and b is perpendicular to both. Right: the camera frame f, s, u at EYE, seen from the side" width="860">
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

#### Matrices

<p align="center">
  <img src="docs/diagrams/column-major.svg" alt="Matrix4 stores its 4 columns one after the other: 16 floats, the translation in the last column" width="860">
</p>

Product (`impl Mul for Matrix4`): column `j` of `A × B` is `A × (column j of B)`.

<!-- TODO(Theo), 1 à 2 lignes : Pourquoi A × B ≠ B × A ? Qu'est-ce que ça change pour T × orientation × R_auto (que se passerait-il si on inversait T et R) ? -->

<p align="center">
  <img src="docs/diagrams/axis-angle.svg" alt="Rotation of v by an angle theta around a unit axis k, with the Rodrigues formula" width="860">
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
  <img src="docs/diagrams/perspective.svg" alt="Side view of the perspective frustum: two objects of the same height, the far one projects closer to the centre" width="860">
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
  <img src="docs/diagrams/vulkan-correction.svg" alt="The correction matrix flips the y axis and maps depth from [-1, 1] to [0, 1]" width="860">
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

#### Geometry

<p align="center">
  <img src="docs/diagrams/newell.svg" alt="A face that is not flat, its Newell normal, and the same corners projected to 2D by dropping z" width="860">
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
  <img src="docs/diagrams/cross-2d.svg" alt="The sign of cross(a, b, c): positive when the path turns left, negative when it turns right; three signs tell whether p is inside the triangle" width="860">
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

#### Texture and shading

<p align="center">
  <img src="docs/diagrams/planar-uv.svg" alt="Planar projection: the thinnest axis of the bounding box is dropped, the two others become u and v; faces parallel to the dropped axis get stretched" width="860">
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

#### Time and movement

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

### Technical choices

<!-- TODO(Theo): Une ligne de tableau par choix : remplace les … des colonnes « Problem » et « Alternative not kept, and why ».
     Réponds en puces, en français, choix par choix, ici dans ce commentaire ; Claude traduira dans le tableau.
     Questions pour t'aider :

     1. render_finished par image
        - Que se passait-il avec un sémaphore par frame en vol (validation, image présentée trop tôt) ?
        - Pourquoi le nombre d'images peut-il changer quand la swapchain est recréée ?
        - Alternative : quelle autre façon de faire as-tu vue (tuto, spec, extension swapchain_maintenance1) ?
     2. Secondary command buffers
        - Avec un seul modèle, qu'apportent les buffers secondaires ? Les garderais-tu sur un nouveau projet ?
        - Alternative : tout enregistrer dans le buffer primaire, ou enregistrer une seule fois au lieu de chaque frame ?
     3. gl_PrimitiveID
        - Pourquoi gl_PrimitiveID dans un fragment shader demande-t-il la feature geometryShader ?
        - Alternative : une couleur par sommet (le champ color de Vertex) ? Quel problème avec les sommets partagés ?
     4. float au lieu de bool
        - Avec un bool, à quoi ressemblerait le changement de vue ?
        - Pourquoi garder un bool côté CPU ET un float côté GPU ?
     5. Box mapping et clé de déduplication
        - Pourquoi un même sommet peut-il avoir deux UV ? Pourquoi l'axe doit-il être dans la clé ? Que verrait-on sur les arêtes du logo sans lui ?
        - Pourquoi (0, 0) pour les sommets qui ont un vt ? Pourquoi cette valeur ne peut-elle pas être confondue avec de vrais axes ?
        - Alternative : triplanar mapping, qu'est-ce que c'est et pourquoi ne pas l'avoir choisi (normales, coût, sujet) ?
     6. Déplacement relatif à la caméra
        - Avec un déplacement sur les axes du monde, que verrait l'utilisateur en appuyant sur W ?
        - Pourquoi réutiliser camera_basis, déjà écrit pour look_to_rh ?
     7. Orientation en matrice
        - Pourquoi pas trois angles (x, y, z) ? Qu'est-ce que le gimbal lock ?
        - Pourquoi une erreur d'arrondi s'accumule-t-elle ? Alternative : quaternions, ré-orthonormaliser ?
     8. Ear clipping
        - Coût : O(n²) ou O(n³) ? Est-ce un problème ici (trumpet.obj a des faces à 36 sommets) ?
        - Alternatives : triangulation de Delaunay, monotone polygons ?
     9. .spv commités
        - Que se passe-t-il sur un poste de 42 sans glslc ?
        - Risque : un .spv commité qui ne correspond plus au .glsl. Comment l'éviter ?
        - Alternative : compiler depuis Rust (build.rs, crate shaderc) ? Est-ce autorisé par le sujet ?
     10. Culling désactivé
        - Qu'est-ce que le back-face culling ? Pourquoi certains modèles devenaient-ils troués ou invisibles de l'intérieur ?
        - Coût : combien de triangles en plus sont dessinés ? Alternative : garder BACK et corriger l'ordre des sommets (winding) ?

     Fichiers à relire : src/vulkan/sync.rs, src/vulkan/command.rs, src/app.rs, src/app/render.rs, shaders/shader.frag,
     src/vulkan/device.rs, src/model.rs, src/obj.rs, src/math.rs, shaders/compile.sh, Makefile, src/vulkan/pipeline.rs
-->

| # | Choice (in the code) | Problem | Alternative not kept, and why |
| --- | --- | --- | --- |
| 1 | **One `render_finished` semaphore per swapchain image**: `render_finished_semaphores`, `images_in_flight` and the per-image command pools are created with the swapchain and destroyed in `destroy_swapchain` (commit `d2e57d1`) | … | … |
| 2 | **Secondary command buffers**: one primary command buffer per image opens the render pass with `SECONDARY_COMMAND_BUFFERS`, then executes one secondary command buffer per model (`self.models = 1`). From the tutorial | … | … |
| 3 | **`gl_PrimitiveID` for the grey faces**: read in the fragment shader; `create_logical_device` enables `geometry_shader(true)` | … | … |
| 4 | **A `float` instead of a `bool` in the push constants**: `mesh_view_value` (0 to 1) is pushed, `App::mesh_view` stays a `bool` on the CPU | … | … |
| 5 | **Box mapping and the deduplication key**: axes chosen per triangle (`get_normal_axis_max`); key of `unique_vertices` = `(FaceVertex, axes)`, axes `(0, 0)` for corners with a `vt`. Planar projection still on `N` | … | … |
| 6 | **Movement relative to the camera**: held keys build a direction in `(forward, right, up)` with `camera_basis`, converted to world space | … | … |
| 7 | **Orientation stored as a matrix**: `orientation: Matrix4` starts at the identity, multiplied on the right by a small rotation each frame | … | … |
| 8 | **Ear clipping instead of a fan**: see [section 3](docs/how-it-works.md#3-triangulation-fan-then-ear-clipping) (commit `cb4ef8b`) | … | … |
| 9 | **Precompiled `.spv` committed, `glslc` optional**: `shaders/compile.sh` uses `glslc` from `PATH` or `~/.local/bin`, otherwise keeps the committed `.spv`, fails only if they are missing (commit `d9b0936`) | … | … |
| 10 | **Culling disabled**: `cull_mode(NONE)` (was `BACK`, commit `557678c`) | … | … |

### Bugs & lessons learned

Click on a bug to see what changed in the code.

<!-- TODO(Theo): Pour chaque bug, une seule ligne « Lesson » : pourquoi ça cassait, puis ce que tu en retiens.
     Réponds en français dans le TODO du bug, Claude traduira. Complète aussi les « (to describe / to confirm by Theo) ».
     Questions pour t'aider :
     - Pour chaque bug : comment l'as-tu remarqué (à l'écran, Valgrind, VmRSS, validation, println!) ?
     - Quel outil ou réflexe t'aurait fait gagner du temps ?
     - Les bugs 1, 2, 8 et 9 n'apparaissent pas dans l'historique Git : sont-ils bien arrivés, et dans quel fichier ?
     - Le bug 6 : quel message de validation as-tu eu ?
     Fichiers à relire : git log, src/math.rs, src/app.rs, src/app/render.rs, src/vulkan/render_pass.rs, src/vulkan/instance.rs
-->

#### Math

<details>
<summary><b>1.</b> The model orbits around a point instead of rotating on itself</summary>

- **What changed in the code:** `Matrix4 × Vector4` now reads the matrix by columns (`self.x.x * rhs.x + self.y.x * rhs.y + …`).
- **Commit:** (to confirm by Theo)
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>2.</b> Wrong rotation</summary>

- **What changed in the code:** one term of `from_axis_angle` fixed.
- **Commit:** (to confirm by Theo)
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

#### Memory

<details>
<summary><b>3.</b> Memory grows every frame</summary>

- **What changed in the code:** `resize_with(image_index + 1)` removed from `update_secondary_command_buffer`; the list is sized in `create_command_buffers`. The line was in the tutorial's text, not in its source code.
- **Commit:** `04c4605`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>4.</b> Memory grows at each window resize</summary>

- **What changed in the code:** per-image command pools destroyed in `destroy_swapchain` and recreated with the swapchain. The tutorial's repository has the same leak.
- **Commit:** `d2e57d1`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

#### Vulkan

<details>
<summary><b>5.</b> No validation message while the program runs</summary>

- **What changed in the code:** `create_debug_utils_messenger_ext` called after the instance is created (before, the callback was only chained to `create_instance`).
- **Commit:** `04c4605`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>6.</b> <i>(symptom to describe by Theo)</i>: depth access flag in the render pass dependency</summary>

- **What changed in the code:** `DEPTH_STENCIL_ATTACHMENT_READ` replaced by `DEPTH_STENCIL_ATTACHMENT_WRITE` in the render pass dependency.
- **Commit:** `04c4605`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>7.</b> Error when the window is resized</summary>

- **What changed in the code:** `OUT_OF_DATE_KHR` from `acquire_next_image_khr` is matched: the swapchain is recreated and the frame skipped (before, `?` returned the error).
- **Commit:** `04c4605`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>8.</b> <i>(symptom to describe by Theo)</i>: texture reload destroyed the wrong pool</summary>

- **What changed in the code:** the texture reload destroys the descriptor pool instead of the command pool.
- **Commit:** (to confirm by Theo)
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>9.</b> <i>(symptom to describe by Theo)</i>: <code>render_finished</code> semaphore index</summary>

- **What changed in the code:** `render_finished` semaphores indexed by `image_index` instead of `frame` (comment removed in `798a975`).
- **Commit:** (to confirm by Theo: fixed before the first commit)
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

#### Geometry, animation and files

<details>
<summary><b>10.</b> The model jumps when the rotation speed changes</summary>

- **What changed in the code:** the angle is accumulated, `curr_angle += ang_vel × dt`, instead of `ang_vel × total time`.
- **Commit:** `e3085d6`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>11.</b> Triangles outside concave faces</summary>

- **What changed in the code:** fan triangulation replaced by ear clipping; test file `concave_test.obj` added.
- **Commits:** `cb4ef8b`, `b36c222`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>12.</b> Model shown upside down</summary>

- **What changed in the code:** axes reordered `(x, y, z)` → `(z, x, y)` in `build_vertex`.
- **Commit:** `8fbe375`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

<details>
<summary><b>13.</b> Panic on a texture that is not 1024×1024</summary>

- **What changed in the code:** the size check returns an error with the expected size instead of `panic!` (the check came from the tutorial).
- **Commit:** `9fe9953`
- **Lesson:** <!-- TODO(Theo): une ligne, pourquoi ça cassait + ce que tu en retiens -->

</details>

### Project structure

```text
.
├── Cargo.toml                 crates and their versions
├── Cargo.lock                 exact versions of every dependency
├── Makefile                   build rules (see Instructions)
├── README.md                  this file
├── docs/diagrams/             README figures (SVG, adapt to light and dark themes) and make_diagrams.py
├── docs/images/               banner, screenshots (list in docs/images/README.md), make_banner.py
├── resources/
│   ├── model/
│   │   ├── 42.obj             default model (DEFAULT_MODEL), triangles and quads
│   │   ├── 42_bugged.obj      42.obj with a malformed `v` line (line 6), to test errors
│   │   ├── concave_test.obj   a concave "L" face (6 vertices) and a star face (10 vertices)
│   │   ├── shuttle.obj        space shuttle, triangles and quads
│   │   ├── teapot.obj         Utah teapot, triangles
│   │   ├── teapot2.obj        Utah teapot, Blender export (other coordinates)
│   │   ├── trumpet.obj        trumpet, faces up to 36 vertices
│   │   └── viking_room.obj    the only model with `vt` coordinates (v/vt/vn)
│   └── texture/
│       ├── bark.ppm           1024×1024 P6
│       ├── chaton.ppm         1024×1024 P6
│       └── viking_room.ppm    1024×1024 P6, made for viking_room.obj
├── shaders/
│   ├── compile.sh             compiles the GLSL with glslc, or keeps the .spv
│   ├── shader.vert            vertex shader (GLSL 450)
│   ├── shader.frag            fragment shader (GLSL 450)
│   ├── vert.spv               compiled vertex shader (committed)
│   └── frag.spv               compiled fragment shader (committed)
└── src/
    ├── main.rs                window, event loop, keyboard dispatch
    ├── key.rs                 key mapping, Signal enum, file picker, texture index
    ├── app.rs                 App: create, recreate_swapchain, destroy
    ├── app/
    │   ├── data.rs            AppData: every Vulkan handle + model and texture state
    │   └── render.rs          one frame, reload model/texture, command buffers, uniform buffer
    ├── math.rs                vectors, Matrix4, Deg/Rad, perspective, look-at, camera_basis
    ├── model.rs               Vertex, load_model (centre, scale, UVs: planar or box mapping, deduplication)
    ├── obj.rs                 OBJ parser, ear clipping, bounding box
    ├── ppm.rs                 PPM (P6) parser
    ├── vulkan.rs              list of the vulkan/ modules
    └── vulkan/
        ├── instance.rs        instance, validation layer, debug callback
        ├── device.rs          GPU choice, queue families, MSAA, logical device
        ├── swapchain.rs       swapchain and its image views
        ├── render_pass.rs     render pass (colour MSAA, depth, resolve)
        ├── pipeline.rs        graphics pipeline, push constant ranges, shader modules
        ├── framebuffer.rs     one framebuffer per swapchain image
        ├── attachment.rs      MSAA colour image, depth image, depth format
        ├── command.rs         command pools, command buffers, one-time commands
        ├── sync.rs            semaphores and fences
        ├── descriptor.rs      descriptor set layout, pool and sets
        ├── buffer.rs          buffers: vertex, index, uniform, staging
        ├── image.rs           images, image views, layout transitions, buffer → image copy
        ├── memory.rs          memory type selection
        └── texture.rs         texture loading, sampler, mipmaps
```

<details>
<summary><b>Module dependencies</b> (who uses whom)</summary>

<p align="center">
  <img src="docs/diagrams/modules.svg" alt="Module dependencies of src/" width="900">
</p>

</details>

### Known limitations / future work

<!-- TODO(Theo): Liste les limites connues et ce que tu ferais ensuite. Une puce par limite : le problème, puis la piste.
     Pistes :
     - box mapping : coutures visibles entre deux zones projetées sur des axes différents → triplanar mapping ;
     - dérive de la matrice d'orientation (erreurs d'arrondi accumulées) → quaternions ou ré-orthonormalisation ;
     - zones grises vis-à-vis du sujet : crates rfd (sélecteur de fichiers), anyhow / thiserror, et tobj, présent dans Cargo.toml mais pas utilisé dans src/ ;
     - pas d'argument en ligne de commande pour choisir le .obj ;
     - parser PPM : P6 seulement, maxval 255, un élément d'en-tête par ligne ;
     - pas de mode fil de fer (PolygonMode::FILL seulement), pas d'éclairage (les normales vn sont lues mais pas utilisées) ;
     - geometryShader demandé à la création du device mais pas vérifié au choix du GPU ;
     - aucun test (make test ne lance rien), aucun modèle de test avec des indices négatifs.
     Questions pour t'aider :
     - Qu'est-ce qui te gêne le plus aujourd'hui dans ton code ?
     - Si tu refaisais le projet, que ferais-tu dans un autre ordre ?
     Fichiers à relire : Cargo.toml, src/model.rs, src/ppm.rs, src/vulkan/device.rs, src/vulkan/pipeline.rs
-->

---

## Resources

### References

**Vulkan**

- [Vulkan Tutorial (Rust), Kyle Mayes, with `vulkanalia`](https://kylemayes.github.io/vulkanalia/): base of the Vulkan code (chapters 1 to 37), in particular [Swapchain recreation](https://kylemayes.github.io/vulkanalia/swapchain/recreation.html), [Push constants](https://kylemayes.github.io/vulkanalia/dynamic/push_constants.html), [Recycling command buffers](https://kylemayes.github.io/vulkanalia/dynamic/recycling_command_buffers.html) and [Secondary command buffers](https://kylemayes.github.io/vulkanalia/dynamic/secondary_command_buffers.html)
- [`vulkanalia` repository](https://github.com/KyleMayes/vulkanalia) and [the tutorial's source code](https://github.com/KyleMayes/vulkanalia/tree/master/tutorial/src)
- [`vulkanalia` 0.35.0 API documentation](https://docs.rs/vulkanalia/0.35.0/vulkanalia/)
- [Vulkan Tutorial (original C++ version), Alexander Overvoorde](https://vulkan-tutorial.com/)
- [Vulkan specification](https://docs.vulkan.org/spec/latest/index.html)
- [The new Vulkan coordinate system, Matthew Wellings](https://matthewwellings.com/blog/the-new-vulkan-coordinate-system/) (the correction matrix)

**Math**

- [`cgmath` documentation](https://docs.rs/cgmath/latest/cgmath/): the math crate used by the tutorial, replaced by `src/math.rs`
- [OpenGL Projection Matrix, Song Ho Ahn](https://www.songho.ca/opengl/gl_projectionmatrix.html)
- [LearnOpenGL: Coordinate Systems](https://learnopengl.com/Getting-started/Coordinate-Systems) and [Camera](https://learnopengl.com/Getting-started/Camera)
- [Rodrigues' rotation formula (Wikipedia)](https://en.wikipedia.org/wiki/Rodrigues%27_rotation_formula)
- [Cross product (Wikipedia)](https://en.wikipedia.org/wiki/Cross_product)

**Shaders and GLSL**

- Khronos GLSL reference pages: [`mix`](https://registry.khronos.org/OpenGL-Refpages/gl4/html/mix.xhtml), [`mod`](https://registry.khronos.org/OpenGL-Refpages/gl4/html/mod.xhtml), [`clamp`](https://registry.khronos.org/OpenGL-Refpages/gl4/html/clamp.xhtml), [`gl_PrimitiveID`](https://registry.khronos.org/OpenGL-Refpages/gl4/html/gl_PrimitiveID.xhtml)
- [GLSL 4.60 specification](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.4.60.html)
- [The Book of Shaders](https://thebookofshaders.com/)
- [LearnOpenGL: Shaders](https://learnopengl.com/Getting-started/Shaders)

**Window and events**

- [`winit` 0.29.15 documentation](https://docs.rs/winit/0.29.15/winit/) and [repository](https://github.com/rust-windowing/winit)
- [`rfd` 0.17.2 documentation](https://docs.rs/rfd/0.17.2/rfd/)

**File formats**

- [Wavefront .obj file (Wikipedia)](https://en.wikipedia.org/wiki/Wavefront_.obj_file)
- [OBJ files, John Burkardt's collection](https://people.sc.fsu.edu/~jburkardt/data/obj/obj.html)
- [PPM format specification (Netpbm)](https://netpbm.sourceforge.net/doc/ppm.html)

**Geometry and texturing**

- [Triangulation by Ear Clipping, David Eberly (PDF)](https://www.geometrictools.com/Documentation/TriangulationByEarClipping.pdf)
- [Calculating a Surface Normal, Khronos OpenGL wiki](https://www.khronos.org/opengl/wiki/Calculating_a_Surface_Normal) (Newell's method)
- [Triplanar Mapping, Catlike Coding](https://catlikecoding.com/unity/tutorials/advanced-rendering/triplanar-mapping/)
- [Blender manual, Image Texture node ("Box" projection)](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/image.html)

<!-- TODO(Theo): Les liens Khronos wiki (Calculating a Surface Normal) et songho.ca n'ont pas pu être vérifiés automatiquement
     (le site bloque les requêtes non-navigateur). Les liens ajoutés dans « Math » (cgmath, LearnOpenGL Camera, Wikipedia) non plus.
     Ouvre-les dans un navigateur. Ajoute les ressources que tu as vraiment utilisées et retire celles que tu n'as pas lues. -->

### AI usage

AI (Claude, by Anthropic) was used during this project. The list below is **to be checked and completed by Theo**.

- **Main role: teaching assistant.** The AI guided with questions instead of giving the code, in particular for `math.rs`, the OBJ and PPM parsers, keyboard handling, the file browsing, texture switching, movement and rotation, the steps of ear clipping (Newell normal, 2D projection, geometric tests) and the steps of box mapping (normal of each triangle, choice of the axes, deduplication key).
- **Explaining concepts:** Vulkan objects and synchronisation, the column-major convention, the cross product, the camera frame, UV coordinates and box mapping, modulo to loop over a list, GLSL.
- **Debugging help:** finding memory leaks (Valgrind tests, `VmRSS`, `println!`), reading validation errors, comparing the code with the tutorial's official repository.
- **Code written by the AI at Theo's request:**
  - refactor of the per-image resources (command pools and sync objects recreated with the swapchain);
  - the `make deps` rule and fixes to the `Makefile`;
  - `shaders/compile.sh`;
  - the test file `resources/model/concave_test.obj`.
- **Code review:** idiomatic Rust, naming, consistency with the subject.
- **This README:** structure, diagrams, tables, the facts and formulas copied from the code, the banner and the figures (`docs/images/make_banner.py`, `docs/diagrams/make_diagrams.py`).

I used this AI mainly to comprehend key features of Vulkan for a future autonomous usage of this API.  
To make sure I understood correctly the features and the notion used in this project, I used Claude as a secondary peer reviewer.  
It only happened when my friends nor google couldn't help grasp the notion needed by the project.
