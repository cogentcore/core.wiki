# OpenGL design

Current strategy is to start with OpenGL and get stuff working, and then migrate to Vulkan in a second step.  Key is to develop a good strategy overall that will be portable.

How to code opengl to be vulkan-friendly:
* https://developer.nvidia.com/opengl-vulkan
* https://www.slideshare.net/CassEveritt/approaching-zero-driver-overhead
* http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-9-vbo-indexing/
* key overall point is to batch as much stuff as possible, combining as much junk into one big vertex and index list, and just using everything as triangles (or trianglestrip -- latter should be more efficient but need to research), using drawelements instead of arrays (i.e., use indexing)
* in vulkan GLSL, all bindings are specified explicitly, but this is not possible in 4.1 which we need to stick with for mac os compatibility.  thus, need to abstract over bindings.


## Program abstraction

* each program deals with a particular case: opaque, transparent, shadows, etc -- most efficient to batch everything according to these factors.  transparent comes last.  and within that, faces need to be sorted.

* shadows etc require multiple programs and steps and sorting..

* Vertex and Fragment shaders need to use Uniform Buffer Objects (UBO) which can be shared across programs and more quickly updated.

* so, probably have: Pass, which has single aggregated vertex and index list, and multiple possible programs

* each object can be tagged with property flags to determine which pass it requires.

* use GPU to precompute bounding boxes: https://www.gamedev.net/articles/programming/graphics/computation-of-bounding-primitives-on-the-gpu-r2582/

* and to precompute camera-based geometry -- assume relatively static camera with more dynamic scene updates, as opposed to the converse.

* keep all the elements separate: geometry, material, transform, etc.  Including shader programs.  Maximum combinatorial flexibility.  not clear if Qt3D really obeys this principle, but Inventor does, and probably other systems do to.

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


