# Technical choices

[← Back to the README](../README.md#technical-choices)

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
| 8 | **Ear clipping instead of a fan**: see [section 3](how-it-works.md#3-triangulation-fan-then-ear-clipping) (commit `cb4ef8b`) | … | … |
| 9 | **Precompiled `.spv` committed, `glslc` optional**: `shaders/compile.sh` uses `glslc` from `PATH` or `~/.local/bin`, otherwise keeps the committed `.spv`, fails only if they are missing (commit `d9b0936`) | … | … |
| 10 | **Culling disabled**: `cull_mode(NONE)` (was `BACK`, commit `557678c`) | … | … |
