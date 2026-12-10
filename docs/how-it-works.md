# How it works

[← Back to the README](../README.md#further-explanation)

> [!NOTE]
> This page is part of the [Technical overview](../README.md#technical-overview) of Scop. It follows the code, file by file, and uses the words of [Words to know](../README.md#words-to-know) and the names from the code (`written like this`).

## 1. The data pipeline

<p align="center">
  <img src="diagrams/data-pipeline.svg" alt="The data pipeline on a square face: parse_obj, triangulate_face, load_model, staging buffer, cmd_draw_indexed" width="860">
</p>

So, how does the data pipeline work?  

Basically, we grab a whole bunch of data from the `.obj` file: where the vertices of our beloved faces are. Indeed, a `.obj` sometimes gives faces with 4 corners or more with all the informations we need.

Then the model goes through 4 steps:

1. **Triangulate**: the faces. Triangles are the basic building block of 3D rendering, the easiest shape for the GPU to compute, so we need to cut each faces into triangles of 3 indices.
2. **Resize and centre**: otherwise the display would depend on the raw coordinates, and each object would be too zoomed in or too zoomed out.
3. **Orient**: so the object shows up the right way round! In my project, up is the Z axis, like in the tutorial.
4. **Send to the GPU**: the vertices and their indices are written into memory the CPU can reach (the staging buffer), then the GPU copies them once into its own, faster memory.

In the code:

- `TARGET_SIZE = 1.5`; a `FaceVertex` is the triplet of indices (position, `vt`, `vn`) of one corner.
- The staging buffer lives in CPU-visible memory; its content is copied once to device-local memory.
- The vertex and index buffers are rebuilt when another model is loaded (`Enter`), when the UV axes change (`1`/`2`/`3`), or when the texture mapping mode changes (`N`).

## 2. The OBJ parser

To display our favourite cat models and other cute stuff, we first need to read a `.obj` file. A `.obj` file is basically made of 4 kinds of data : `v` (vertex), `vt` (vertex texture), `vn` (vertex normal) and `f` (face). By parsing them, I build my `ObjModel`, whose faces are already cut into triangles, which will later be sent to Vulkan.

The indices of each face go through 2 steps:

1. **Read** as `i32`: an OBJ index can be negative, and a `usize` can't hold a negative number.
2. **Resolve** into a 0-based `usize`, the only type Rust accepts to index a `Vec`. A negative index counts back from the last vertex read so far (`-1` is the latest one), so the same `-1` points to a different vertex depending on where the line is in the file.

| Line | Read as | Notes |
| --- | --- | --- |
| `v x y z [w]` | position | `w` is optional and ignored; more values is an error |
| `vt u v [w]` | texture coordinate | `w` optional and ignored |
| `vn x y z` | normal | stored, not used for rendering |
| `f …` | face (3 vertices or more) | triangulated right away |
| anything else (`#`, `o`, `g`, `s`, `usemtl`, empty…) | ignored | |

| Face syntax | Example |
| --- | --- |
| `v` | `f 1 2 3` |
| `v/vt` | `f 1/1 2/2 3/3` |
| `v//vn` | `f 1//1 2//1 3//1` |
| `v/vt/vn` | `f 1/1/1 2/2/1 3/3/1` |

- All corners of one face must use the same syntax (same number of `/`), otherwise `MalformedLine`.
- Indices are read as `i32` (`RawFaceVertex`), then converted to `usize` (`FaceVertex`) by `resolve_index`. Negative indices are accepted; `0` and out-of-range indices give `InvalidIndex`.
- Errors (`ObjError`): `MalformedLine` (line number + content), `InvalidIndex` (line number), `IoError`.
- Test file: `resources/model/42_bugged.obj` has a malformed `v` line (line 6).

## 3. Triangulation: fan, then ear clipping

Before drawing, Scop cuts each face into triangles. A triangle is necessarily flat and convex whereas a quadrilateral may not be. Normals are used for knowing the orientation of a face and so, knowing how to flatten the face to avoid graphical artefacts.

With a concave shape, some triangles may be drawn where the model doesn't want them. This happens because the fan always starts from the first vertex and cuts the triangles from there, even when this vertex doesn't "see" all the other corners: the segment to a hidden corner crosses an edge and leaves the face.

To fix this, we use ear clipping, which cuts the face one "ear" at a time. It never looks for the triangles that go outside: it only keeps the ones it can prove are inside, with 2 tests:

1. **Turn left** at the middle corner: the corners go counterclockwise, so the inside of the face is always on the left. Turning right means a reflex corner, and the triangle would fill the notch.
2. **Hold no other corner**: otherwise a piece of the face's edge pokes into the triangle.

If no corner passes both tests, the face is broken (crossing edges, aligned corners), so we fall back to the fan to still draw something.

- **Fan** (before commit `cb4ef8b`): triangles `(v0, vi, vi+1)` for `i` from 1 to `n − 2`.
- **Ear clipping** (current version): `triangulate_face` in `src/obj.rs`.

<p align="center">
  <img src="diagrams/ear-clipping-loop.svg" alt="Flowchart of triangulate_face: project the face to 2D, cut the first valid ear until 3 corners are left, fan as a fallback" width="860">
</p>

The formulas behind `project_face_2d`, `is_convex` and `is_in_triangle` are in [The math behind Scop](math.md#geometry).

**Example:** the "L" face of `resources/model/concave_test.obj` (`f 1 2 3 4 5 6`, plane `z = 0`). Both triangulations below were computed by running the same steps as the code.

<p align="center">
  <img src="diagrams/ear-clipping-L.svg" alt="The L face triangulated with a fan from vertex 1, where triangles 2 and 3 spill into the notch, and with ear clipping, where every triangle stays inside" width="860">
</p>

Screenshots from Scop:

| Fan (before `cb4ef8b`) | Ear clipping |
| :---: | :---: |
| ![concave_test.obj triangulated with a fan](images/concave_fan.png) | ![concave_test.obj triangulated with ear clipping](images/concave_earclip.png) |

## 4. From the file to the screen: the matrices

Multiplying several matrices together combines them into a single one, describing all the movements of an object in a 3D world.

To find where a point of the `.obj` lands on the screen, we compute 3 matrices ourselves, on the CPU. Each one takes the point to a new space:

1. **Place** the object in the world with `model`. The point starts in model space, centred on the object itself (not on the world!), and `model` is the result of several transformations: the user's inputs, but also automatic variables like the spin.
2. **Look** at it with `view`: we declare a camera and tell it where to look. In fact, it's the whole world that moves, so that the camera ends up at the origin.
3. **Add perspective** with `proj`: the point gets a 4th component, `w`.

Then the GPU does the rest: the vertex shader multiplies the three matrices, then the GPU divides by `w` and turns the result into pixels on its own. Vulkan only hands everything over to the GPU.

The order inside `model` matters: matrices are applied to the vertex from right to left, so the spin `R_auto` comes first, while the object is still centred on the origin, and it spins on itself. Put `T` first, and the object would orbit around the world's origin instead!

Last thing: GLSL always reads a `mat4` column by column (**column-major**), so our Rust matrices must be stored the same way. Otherwise, GLSL would read the transposed matrix: the translation, stored in the last column, would land in the last row, and the object would be distorted or vanish.

<p align="center">
  <img src="diagrams/matrix-chain.svg" alt="From model space to a pixel: model, view and projection matrices, then the division by w" width="860">
</p>

<p align="center">
  <img src="diagrams/model-order.svg" alt="model = T × orientation × R_auto: the automatic spin is applied first, then the manual rotation, then the move" width="860">
</p>

- All three matrices are sent every frame: `model` as a push constant, `view` and `proj` in the uniform buffer (`update_uniform_buffer`). `view` never changes; `proj` changes with the aspect ratio when the window is resized.
- `T = from_translation(curr_position)`, `orientation` = accumulated rotations, `R_auto = from_axis_angle(Z, curr_angle)` (`src/app/render.rs`).
- Vertex shader: `gl_Position = proj * view * model * vec4(inPosition, 1.0)`.
- Camera: `EYE = (3, 0, 1)`, `CENTER = (0, 0, 0)`, `UP = (0, 0, 1)`.
- Storage: **column-major**. `Matrix4 { x, y, z, w }` are the 4 columns (`Vector4`), `#[repr(C)]`; `Matrix4::new(c0r0, c0r1, …)` takes its arguments column by column.

The formulas of each matrix are in [The math behind Scop](math.md#matrices).

## 5. Vulkan objects and their lifecycle

**What each object does**

| Object | Role | Code |
| --- | --- | --- |
| Instance | Connects Scop to the Vulkan library, with the validation layers and the window extensions. | `src/vulkan/instance.rs` |
| Surface | The window, as Vulkan sees it. Needs the instance and the window. | `src/app.rs` (`create_surface`) |
| Physical device | The chosen GPU: it must support our queues, the swapchain, anisotropy and `geometryShader`. Needs the instance and the surface. | `src/vulkan/device.rs` |
| Logical device and queues | Our connection to that GPU, with the features we enable. The graphics queue receives the drawing work, the present queue the images to show. | `src/vulkan/device.rs` |
| Swapchain and image views | The images shown in turn in the window; an image view says how to read an image. Needs the device and the surface. | `src/vulkan/swapchain.rs` |
| Render pass | Describes the attachments (colour, depth, resolve) and what to do with them before and after drawing. Needs the swapchain format. | `src/vulkan/render_pass.rs` |
| Pipeline and pipeline layout | All the fixed drawing state: shaders, vertex layout, viewport, depth test, blending, MSAA. The layout declares the descriptor set layout and the push constants. Needs the render pass. | `src/vulkan/pipeline.rs` |
| Framebuffer | Plugs the real images (MSAA colour, depth, swapchain image) into the render pass attachments. One per swapchain image. | `src/vulkan/framebuffer.rs` |
| Command pool and command buffer | A command buffer records the commands sent to a queue; the pool allocates it. Needs a queue family. | `src/vulkan/command.rs` |
| Descriptor set layout, pool and set | The layout says which resources the shaders expect (uniform buffer, texture); the pool allocates the sets; a set points to the real buffer and texture. | `src/vulkan/descriptor.rs` |
| Buffer and device memory | A buffer holds data (vertices, indices, uniforms), but only once bound to memory allocated from the right memory type. | `src/vulkan/buffer.rs`, `src/vulkan/memory.rs` |
| Image, image view and sampler | An image holds pixels in GPU memory (texture, depth, MSAA colour); the sampler says how the shader reads the texture (filtering, repeat, mipmaps). | `src/vulkan/image.rs`, `src/vulkan/texture.rs` |
| Semaphore and fence | Synchronisation: a semaphore makes GPU work wait for other GPU work, a fence lets the CPU wait for the GPU. | `src/vulkan/sync.rs` |

**When each object is created and destroyed**

| Group | Objects | Rebuilt when | Code |
| --- | --- | --- | --- |
| **Whole program** | entry, instance, debug messenger (dev only), surface, physical device + MSAA sample count, logical device + graphics and present queues, descriptor set layout, global command pool, texture sampler, `image_available` semaphores and `in_flight` fences (×2) | never | `App::create`, `App::destroy` |
| **Swapchain** | swapchain + image views, render pass, pipeline + pipeline layout, MSAA colour image + depth image, framebuffers, uniform buffers, descriptor pool + sets, per-image command pools and command buffers, `render_finished` semaphores, `images_in_flight` | window resized or minimised, `OUT_OF_DATE_KHR`, `SUBOPTIMAL_KHR` | `recreate_swapchain`, `destroy_swapchain` |
| **User request** | texture image + view, descriptor pool + sets | `←` / `→` | `reload_texture` |
| | vertex buffer + index buffer | `Enter`, `1`, `2`, `3`, `N` | `reload_model` |

Basically, everything that depends on the window is rebuilt with the swapchain, and the rest lives as long as the program:

- **The render pass and the pipeline** use the swapchain's format and size (viewport), so they follow it.
- **One per swapchain image**: framebuffers, uniform buffers, descriptor sets, command buffers and `render_finished` semaphores. The number of images can change when the swapchain is recreated.
- **Destroy in reverse order**: an object can't be destroyed while another one still uses it. `device_wait_idle` first waits until the GPU has finished, so nothing in flight gets destroyed.
- **On a texture change**, the descriptor sets still point to the old image view: destroying the pool frees them, and new sets are allocated with the new view.

## 6. Rendering one frame

<p align="center">
  <img src="diagrams/frame-sync.svg" alt="One frame on three lanes, CPU, GPU and presentation, with the fences and semaphores between them" width="1040">
</p>

Each frame follows the figure: wait for the frame's fence, acquire an image, record the commands, submit them, present. A **fence** makes the CPU wait for the GPU; a **semaphore** makes one GPU operation wait for another, without the CPU.

- **`images_in_flight`** remembers which fence uses each swapchain image. With 3 images and 2 frames in flight, `acquire_next_image_khr` can give back an image an older frame is still drawing, so we wait for that fence first.
- **`reset_fences` just before `queue_submit`**: if the frame is skipped after the acquire (`OUT_OF_DATE_KHR`), a fence reset too early would never be signalled, and the next `wait_for_fences` would block forever.
- **The movement is updated at the end of `render`**, with this frame's `dt`, so it shows up on the next frame.
- **Primary and secondary**: the primary command buffer opens and closes the render pass, the secondary one draws the model.

The swapchain needs to allow multiple images in the queue to avoid tearing and visual artefacts.

In the code:

- `MAX_FRAMES_IN_FLIGHT = 2`: `frame` goes 0, 1, 0, 1…; `image_index` is given by `acquire_next_image_khr`.
- `acquire_next_image_khr` returns `OUT_OF_DATE_KHR` → `recreate_swapchain`, the frame is skipped.
- `queue_present_khr` returns `SUBOPTIMAL_KHR` or `OUT_OF_DATE_KHR`, or the window was resized → `recreate_swapchain`.
- Before `wait_for_fences`: model or texture reload if requested (after `device_wait_idle`).
- `update_command_buffer` resets the image's command pool and records one primary and one secondary command buffer. The secondary one binds the pipeline, the vertex and index buffers and the descriptor set, pushes the push constants and calls `cmd_draw_indexed`.
- Present mode: `MAILBOX` if available, otherwise `FIFO`.
- A redraw is requested on every `AboutToWait` event; nothing is drawn while the window is minimised.

## 7. Shaders and push constants

The execution of shaders varies from zero to millions of times per frame : `shader.vert` is executed once per vertex and `shader.frag` is executed once per pixel.

Shaders need to be compiled before they can be used. `shader.vert` and `shader.frag` are compiled into `.spv` files which are loaded by Vulkan.

The vertex shader places each vertex on the screen (`proj × view × model × position`) and passes its UV coordinates on. The fragment shader then picks the colour of each pixel: the texture, a shade of grey, or a mix of both.

Small values that change every frame go through **push constants**, written straight into the command buffer. `model` changes every frame, so it's a push constant; `view` and `proj` almost never change, so they live in the uniform buffer. Both stages share one push constant block: the vertex shader's `mat4` takes the first 64 bytes, so the fragment values start at offset 64.

**Push constants** (72 bytes, two ranges: vertex `[0, 64)`, fragment `[64, 72)`):

| Offset | Size | Type | Name | Stage | Value |
| --- | --- | --- | --- | --- | --- |
| 0 | 64 | `mat4` | `model` | vertex | `T × orientation × R_auto` |
| 64 | 4 | `float` | `opacity` | fragment | `model_index + 1`, so `1.0` (one model) |
| 68 | 4 | `float` | `mesh_view` | fragment | `mesh_view_value`, from `0.0` (texture) to `1.0` (grey) |

**Descriptor set** (one per swapchain image):

| Binding | Type | Stage | Content |
| --- | --- | --- | --- |
| 0 | uniform buffer | vertex | `UniformBufferObject { view: mat4, proj: mat4 }` (128 bytes) |
| 1 | combined image sampler | fragment | current texture |

**Vertex layout** (`Vertex`, 32 bytes):

| Location | Field | Format | Offset |
| --- | --- | --- | --- |
| 0 | `pos` | `vec3` | 0 |
| 1 | `color` | `vec3` | 12 |
| 2 | `tex_coord` | `vec2` | 24 |

**Fragment shader** (`shaders/shader.frag`):

```glsl
float id = float(gl_PrimitiveID);
float shade = clamp((mod(id, 8.0) / 7.0), 0.1, 0.95);
outColor = vec4(mix(texture(texSampler, fragTexCoord).rgb, vec3(shade), pcs.mesh_view), pcs.opacity);
```

- `mesh_view_value` changes by `MESH_VIEW_SPEED × dt` (`MESH_VIEW_SPEED = 5.0`, so 0.2 s from 0 to 1) and is clamped to `[0, 1]`.
- Alpha blending is on (`SRC_ALPHA`, `ONE_MINUS_SRC_ALPHA`).
- The `.spv` files are embedded in the binary at compile time (`include_bytes!` in `src/vulkan/pipeline.rs`).

## 8. Textures and UV coordinates

Each vertex gets UV coordinates, the point of the image it shows, and the GPU fills in the triangle between them. When the `.obj` has no `vt`, Scop generates them by projection (table below).

- **Mipmaps** are copies of the texture, each half the size of the previous one. On a far model, the GPU reads a small copy instead of skipping pixels of the big one, which would flicker.
- **Planar projection** drops one axis for the whole model, so the faces parallel to it (the sides of the 42 logo) get one line of the image stretched over them. **Box mapping** picks the axis per triangle, so every face gets a real projection.

**Loading** (`src/ppm.rs`, `src/vulkan/texture.rs`):

- PPM `P6` only, `maxval = 255`, each header element on its own line, header lines starting with `#` are skipped.
- RGB pixels are converted to RGBA (alpha 255); the size must be `width × height × 4` bytes, otherwise an error (commit `9fe9953`).
- Format `R8G8B8A8_SRGB`; mipmaps generated with `cmd_blit_image`.
- Sampler: `LINEAR` filtering, address mode `REPEAT` on U, V, W, anisotropy 16.
- Textures: every `.ppm` file in `resources/texture/`, sorted by name; `←`/`→` go through them with a modulo.

UV coordinates range from (0, 0), the upper left of the texture, to (1, 1), the lower right. The `.obj` puts the origin of its `vt` at the bottom left, hence the `1 − v` below. If the coordinates go beyond 1, the texture just repeats itself: `TEXTURE_ZOOM` sets how many times.

**UV coordinates** (`build_vertex` in `src/model.rs`):

| Case | UV |
| --- | --- |
| The corner has a `vt` index | `(u, 1 − v)` from the file |
| No `vt` index, planar mode | projection on 2 axes chosen **for the whole model** from the bounding box (formula in [The math behind Scop](math.md#texture-and-shading)) |
| No `vt` index, box mapping | projection on 2 axes chosen **for each triangle** from its normal (formula in [The math behind Scop](math.md#texture-and-shading)) |

- The mode is stored in `AppData::toggle_box_mapping` and switched with `N`; Scop starts in box mode.
- Planar mode: keys `1`, `2`, `3` set `texture_axe` to 0, 1, 2. With key `2` (the default, `texture_axe = 1`), the projection drops the axis where the bounding box is thinnest; keys `1` and `3` keep that axis.
- Box mapping: the normal of each triangle is `(b − a) × (c − a)`; the two kept axes come from `get_normal_axis_max`, the same function used by `project_face_2d` for ear clipping.
- Deduplication key of `unique_vertices`: `(FaceVertex, axes)`. A corner shared by two triangles projected on different axes becomes two vertices. When the corner has a `vt` index, the axes are replaced by `(0, 0)`, so it is not duplicated for nothing.
- `TEXTURE_ZOOM = 1.0`.

| Planar projection | Box mapping |
| :---: | :---: |
| ![42 logo with planar projection](images/42_planar.png) | ![42 logo with box mapping](images/42_boxmapping.png) |

## 9. Keyboard input, movement and rotation

<p align="center">
  <img src="diagrams/key-input.svg" alt="How a key event is handled: movement keys go to pressed_keys, Left Shift changes the speed, other keys return a Signal; every frame, the held keys move and rotate the model" width="900">
</p>

A held key must move the model on every frame, not only when the system sends a key event. So `main.rs` only adds a key to `pressed_keys` when it is pressed and removes it when it is released; every frame, `render` adds up the directions of the held keys.

- **The sum is normalised**, otherwise `W` + `D` would move √2 times faster diagonally.
- **The direction is in camera axes** (forward, right, up), converted to world space with `camera_basis`.
- **The rotation is multiplied on the right** of `orientation`, so the model turns around its own axes. On the left, it would turn around the world's axes.

In the code:

- `pressed_keys` is a `HashSet<KeyCode>`; key events are read in `src/main.rs`, the movement in `App::render`.
- Automatic rotation: `curr_angle` starts at −90°, `ang_vel` at 5°/s.

## 10. Hiding faces and smoothing edges: depth buffer and MSAA

For each pixel, the **depth buffer** stores the depth of the closest face drawn so far. It is cleared to `1.0` (the far plane) at the start of each frame, and with `LESS` a new fragment is kept only if it is closer. Without it, faces would show up in the order of the index buffer: on `teapot.obj`, the spout and the handle could show through the body.

**MSAA** tests several sample points per pixel along the edges of the triangles, then averages them into one colour. This average is written into the resolve image (1 sample), the only kind the swapchain can show. The depth image needs the same sample count as the colour image, because the depth test runs per sample.

The render pass draws into three images:

| Attachment | Format | Samples | After the render pass |
| --- | --- | --- | --- |
| 0: colour | swapchain format | `msaa_samples` | resolved into attachment 2 |
| 1: depth | first supported of `D32_SFLOAT`, `D32_SFLOAT_S8_UINT`, `D24_UNORM_S8_UINT` | `msaa_samples` | not kept (`DONT_CARE`) |
| 2: resolve | swapchain format | 1 | presented (`PRESENT_SRC_KHR`) |

- Depth test: `depth_test_enable(true)`, `depth_write_enable(true)`, `depth_compare_op(LESS)`.
- Clear values at the start of each frame: colour `(0, 0, 0, 1)`, depth `1.0`.
- `msaa_samples`: the highest count (64 down to 2) supported by **both** `framebuffer_color_sample_counts` and `framebuffer_depth_sample_counts`, otherwise 1.
- The colour and depth images are recreated with the swapchain (they have its size).
