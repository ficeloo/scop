# Bugs & lessons learned

[← Back to the README](../README.md#bugs--lessons-learned)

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

## Math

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

## Memory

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

## Vulkan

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

## Geometry, animation and files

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
