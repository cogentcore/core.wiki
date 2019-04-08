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

* resolved: each node has name of material, name of geometry.  for geometry, how does it "localize" the geom for its unique transform?  and for pure colors (non-texture mats), a separate material only makes sense as a whole-object color, not for per-face (vertex) colors.

    + for optimal efficiency, want to pack as many verticies etc into one draw as possible. but the limiting factor are textures.  generally rather difficult to share textures in shaders.  thus, need different strategies for each type of material -- that is major sorting factor for render passes.
    
    + colors can be per group / obj, per face, per vertex.  *final drawElements render is always per vertex, so everything needs to be compiled down to that level (unless it is constant and can be put into a uniform)*  Thus, per material same color objs can all be rendered together in one pass, and likewise per-vertex colors can all be rendered together using a common shared mega-buffer of verticies..
    
    + so each *material* drives the render order (consistent with each material requiring a different shader).  and each material compiles shared buffers across nodes.  store back-pointers to nodes from each material.
    


## Program abstraction

* each program deals with a particular case: opaque, transparent, shadows, etc -- most efficient to batch everything according to these factors.  transparent comes last.  and within that, faces need to be sorted.

* shadows etc require multiple programs and steps and sorting..

* Vertex and Fragment shaders need to use Uniform Buffer Objects (UBO) which can be shared across programs and more quickly updated.

* so, probably have: Pass, which has single aggregated vertex and index list, and multiple possible programs

* each object can be tagged with property flags to determine which pass it requires.

## Bounding boxes

* in 2D, it was critical to maintain computed bounding boxes to optimize rendering part and event processing -- same principle.

* use GPU to precompute bounding boxes: https://www.gamedev.net/articles/programming/graphics/computation-of-bounding-primitives-on-the-gpu-r2582/

* and to precompute camera-based geometry -- assume relatively static camera with more dynamic scene updates, as opposed to the converse.  this allows zdepth bbox to be precomputed etc.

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


