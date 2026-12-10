# Bugs & lessons learned

[← Back to the README](../README.md#bugs--lessons-learned)

Click on a bug to see what changed in the code.

## Math

<details>
<summary><b>1.</b> The model orbits around a point instead of rotating on itself</summary>

- **What changed in the code:** `Matrix4 × Vector4` now reads the matrix by columns (`self.x.x * rhs.x + self.y.x * rhs.y + …`).
- **Commit:** none (fixed before being committed)
- **Lesson:** the product read a column-major matrix as if it were stored by rows, so it used the transposed matrix. When writing math by hand, check the storage convention first.

</details>

<details>
<summary><b>2.</b> Wrong rotation</summary>

- **What changed in the code:** one term of `from_axis_angle` fixed.
- **Commit:** none (fixed before being committed)
- **Lesson:** one wrong term among 9 is enough to break a rotation. Test each formula on a simple case (axis Z, 90°) before trusting it.

</details>

## Memory

<details>
<summary><b>3.</b> Memory grows every frame</summary>

- **What changed in the code:** `resize_with(image_index + 1)` removed from `update_secondary_command_buffer`; the list is sized in `create_command_buffers`. The line was in the tutorial's text, not in its source code.
- **Commit:** `04c4605`
- **Lesson:** each time `image_index` went back to 0, the list was truncated: the secondary command buffers were lost and new ones allocated. Rust frees the `Vec`, not the Vulkan objects inside.

</details>

<details>
<summary><b>4.</b> Memory grows at each window resize</summary>

- **What changed in the code:** per-image command pools destroyed in `destroy_swapchain` and recreated with the swapchain. The tutorial's repository has the same leak.
- **Commit:** `d2e57d1`
- **Lesson:** the per-image command pools were created again at each swapchain recreation, but never destroyed. Everything created in `recreate_swapchain` must be destroyed in `destroy_swapchain`.

</details>

## Vulkan

<details>
<summary><b>5.</b> No validation message while the program runs</summary>

- **What changed in the code:** `create_debug_utils_messenger_ext` called after the instance is created (before, the callback was only chained to `create_instance`).
- **Commit:** `04c4605`
- **Lesson:** a callback chained to `create_instance` only covers the creation and destruction of the instance. If the validation layers are silent, make sure they actually work.

</details>

<details>
<summary><b>6.</b> The render pass dependency ignores the depth writes</summary>

- **What changed in the code:** `DEPTH_STENCIL_ATTACHMENT_READ` replaced by `DEPTH_STENCIL_ATTACHMENT_WRITE` in the render pass dependency.
- **Commit:** `04c4605`
- **Lesson:** with `depth_write_enable(true)`, the depth test writes to the depth image, so the dependency must wait for writes, not only reads. A missing barrier can work on one GPU and break on another.

</details>

<details>
<summary><b>7.</b> Error when the window is resized</summary>

- **What changed in the code:** `OUT_OF_DATE_KHR` from `acquire_next_image_khr` is matched: the swapchain is recreated and the frame skipped (before, `?` returned the error).
- **Commit:** `04c4605`
- **Lesson:** `OUT_OF_DATE_KHR` is not a fatal error: it means the swapchain no longer matches the window and must be recreated. Some Vulkan errors are normal events.

</details>

<details>
<summary><b>8.</b> The texture reload destroys the wrong pool</summary>

- **What changed in the code:** the texture reload destroys the descriptor pool instead of the command pool.
- **Commit:** none (fixed before being committed)
- **Lesson:** the descriptor sets point to the texture's image view, so the descriptor pool is the one to rebuild. Before destroying an object, know exactly who uses it.

</details>

<details>
<summary><b>9.</b> <code>render_finished</code> semaphores indexed by frame</summary>

- **What changed in the code:** `render_finished` semaphores indexed by `image_index` instead of `frame` (comment removed in `798a975`).
- **Commit:** none (fixed before being committed)
- **Lesson:** presentation waits on the semaphore of an image, not of a frame: anything tied to presentation must follow `image_index`. See [choice 1](technical-choices.md).

</details>

## Geometry, animation and files

<details>
<summary><b>10.</b> The model jumps when the rotation speed changes</summary>

- **What changed in the code:** the angle is accumulated, `curr_angle += ang_vel × dt`, instead of `ang_vel × total time`.
- **Commit:** `e3085d6`
- **Lesson:** `ang_vel × total time` recomputes the whole angle with the new speed, so the model jumps. Accumulating `ang_vel × dt` keeps the angle already done.

</details>

<details>
<summary><b>11.</b> Triangles outside concave faces</summary>

- **What changed in the code:** fan triangulation replaced by ear clipping; test file `concave_test.obj` added.
- **Commits:** `cb4ef8b`, `b36c222`
- **Lesson:** the fan assumes the first vertex sees all the others, which is only true for convex faces. A small test file with the tricky case made the bug visible and the fix easy to check.

</details>

<details>
<summary><b>12.</b> Model shown upside down</summary>

- **What changed in the code:** axes reordered `(x, y, z)` → `(z, x, y)` in `build_vertex`.
- **Commit:** `8fbe375`
- **Lesson:** the `.obj` files are Y-up, while Scop's camera is Z-up, like the tutorial's: the axes have to be reordered when loading.

</details>

<details>
<summary><b>13.</b> Panic on a texture that is not 1024×1024</summary>

- **What changed in the code:** the size check returns an error with the expected size instead of `panic!` (the check came from the tutorial).
- **Commit:** `9fe9953`
- **Lesson:** the tutorial only loads its own texture, so a `panic!` was fine there. With user files, a bad size is an expected case and deserves a clear error.

</details>
