# Project structure

[← Back to the README](../README.md#further-explanation)

```text
.
├── Cargo.toml                 crates and their versions
├── Cargo.lock                 exact versions of every dependency
├── Makefile                   build rules (see Instructions)
├── README.md                  the main page
├── docs/
│   ├── how-it-works.md        the code explained step by step
│   ├── math.md                every formula of the code
│   ├── technical-choices.md   choices, problems and alternatives
│   ├── lessons.md             bugs and lessons learned
│   ├── project-structure.md   this file
│   ├── diagrams/              figures (SVG, adapt to light and dark themes)
│   └── images/                banner and screenshots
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

## Module dependencies

<p align="center">
  <img src="diagrams/modules.svg" alt="Module dependencies of src/" width="900">
</p>
