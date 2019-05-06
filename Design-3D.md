# OpenGL design

Current strategy is to start with OpenGL and get stuff working, and then migrate to Vulkan in a second step.  Key is to develop a good strategy overall that will be portable.

How to code opengl to be vulkan-friendly:
* https://developer.nvidia.com/opengl-vulkan
* https://www.slideshare.net/CassEveritt/approaching-zero-driver-overhead
* http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-9-vbo-indexing/
* key overall point is to batch as much stuff as possible, combining as much junk into one big vertex and index list, and just using everything as triangles (or trianglestrip -- latter should be more efficient but need to research), using drawelements instead of arrays (i.e., use indexing)
* in vulkan GLSL, all bindings are specified explicitly, but this is not possible in 4.1 which we need to stick with for mac os compatibility.  thus, need to abstract over bindings.

## Fundamental design for combinatorial, resource efficiency

* scenegraph generally good for nesting group of geom elements and putting common transforms and materials at appropriate levels to automatically apply.

    + alternative is a more explicit set of properties for each node, and then it is just more verbose to "paint" or "style" properties across nodes.

    + 2D gi and css actually combine both approaches: some style properties are automatically inherited, and others require explicit inherit tag, and then there are also css classes that can be used for efficient painting..
    
    + emergent used to be strictly inheritance-based, and now switched to pure class-based styling, for greater flexibilty and more explicit behavior (vs. unintentional automatic inheritance).
    
    + svg inherits transforms *only* -- otherwise all paint / fill ("material") properties must be set explicitly.

    + in any case, each node has its full set of "compiled" params needed for rendering (as in gi.Style), and the only question is how do those things get set.  Probably adopt SVG standard and inherit transforms but not materials.

* unlike 2D, each 3D element can be very resource heavy (textures, complex geometries), so each node should not directly contain its values, but rather point to them (with names, not actual pointers!).

    + problem: greatly complexifies the interdependencies.  need a common repository for everything..
    
    + use `map[string]*Resource` for repository, and names for each resource, not direct pointers!
    
    + `obj` files use material resources, but not verticies: https://en.wikipedia.org/wiki/Wavefront_.obj_file -- not really for entire scenes -- just for individual objects, so this could be loaded into resource itself.  note colors can be added per-vertex in v spec..
    
    + `collada` is XML: https://en.wikipedia.org/wiki/COLLADA -- not sure how re-use works.

* Resolved: follow the SVG model, where each node has its own material properties (but for textures, these are names of a central resource), its own local transform matrix that also inherits automatically the overall world transforms cumulatively from parents, and a name of the Mesh representing its shape, which is managed centrally.  The renderer always applies the MVP (model, view, projection) matrix anyway, so that allows a common vertex buffer array of Mesh info to be efficiently re-used repeatedly across many nodes.  The Mesh can also optionally have colors per vertex, which are used if present and override the material properties.

    + for optimal efficiency, want to pack as many vertexes etc into one draw as possible. but the limiting factor are textures.  generally rather difficult to share textures in shaders.  thus, need different strategies for each type of material -- that is major sorting factor for render passes.
    
    + colors can be per group / obj, per face, per vertex.  *final drawElements render is always per vertex, so everything needs to be compiled down to that level (unless it is constant and can be put into a uniform)*  Although in principle it would be possible to batch larger than a single Object if they share color etc, in practice they need different MVP matricies and it is not possible.
    
    + the renderer manages which shaders to use depending on the material properties (including transparency, which must be rendered last).  this is all very standard logic -- g3n definitely has it.

## Program abstraction

* each program deals with a particular case: uniform colors, per-vertex colors, textures, and eventually shadows, etc -- most efficient to batch everything according to these factors.  transparent comes last.  and within that, faces could even be sorted.

* shadows etc require multiple programs and steps and sorting..

* Vertex and Fragment shaders need to use Uniform Buffer Objects (UBO) which can be shared across programs and more quickly updated.

## Bounding boxes

* in 2D, it was critical to maintain computed bounding boxes to optimize rendering part and event processing -- same principle.

* while could use GPU to precompute bounding boxes: https://www.gamedev.net/articles/programming/graphics/computation-of-bounding-primitives-on-the-gpu-r2582/ -- typically we won't actually have so many objects, and each object itself can be more complex, so easier just to do it all on the CPU.  Mesh has the original bbox info which just needs to be xformed.

# Vulkan Notes

* https://github.com/vulkan-go -- has everything except MoltenVK and SDK
   + glfw -- have an update to go-gl/glfw that supports 3.3 pre-version -- need this!
   + demos -- work!
   + asche -- higher-level api -- need to investigate.

* vulkan sdk download: https://vulkan.lunarg.com/doc/sdk/1.1.101.0/mac/getting_started.html
   + make install: 
```sh
$ tar -xzf vulkan-sdk.tar.gz 
$ cd vulkansdk-macos-1.1.101.0/
$ sudo cp -av MoltenVK/macOS/framework/MoltenVK.framework /Library/Frameworks/
$ sudo cp -av macOS/Frameworks/vulkan.framework /Library/Frameworks/
```
* `brew install glslang`
    + not needed: https://github.com/KhronosGroup/glslang/releases/tag/master-tot -- get glslangValidator that compiles glsl shader language in to vulkan SPIRV byte-code

* MoltenVK maps Vulkan onto Apple's Metal -- just a few things missing.
* https://github.com/KhronosGroup/MoltenVK
* install is a bit lengthy, and no homebrew avail: https://github.com/KhronosGroup/MoltenVK/issues/509
* brew cask install apenngrace/vulkan/vulkan-sdk fails
* glfw is often used to create a vulkan window etc: https://www.glfw.org/index.html -- 3.3 is 98% done but not yet..
* https://github.com/go-gl/glfw wrapper for glfw 3.2.1 is available, but it DOES NOT support vulkan as far as I can tell.  updated one in vulkan-go does..


