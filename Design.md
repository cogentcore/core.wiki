This page has info on overall design.  See:

* [[Design 2D|Design 2D]] -- 2D design
* [[Design 3D|Design 3D]] -- 3D design

# Design Principles

* As much as possible is common across platforms, using a common simple, coherent codebase, with well-defined event inputs and rendering results on a generic image structure -- could easily render offscreen or in tests with simulated events etc.  Also allows 2D to be easily embedded in 3D or anything else.

* Leverage existing dominant standards for all arbitrary things like names of style parameters, etc.  HTML / CSS / SVG standards used to maximize ease of porting existing web apps.

* Very little hiding of fields, methods (lowercase): the implementation is designed to be the "obvious" way to implement it using ideomatic, standard Go elements.  We do not anticipate it ever changing significantly, and there is no need to obsess about binary compatibility, which seems to completely hamstring projects such as Qt, causing an insane amount of extra work and code obfuscation.  Furthermore, everything is designed to be easily subclassed and re-implemented to suit custom needs, with a conscious effort to provide functionality in elemental components that can easily be modified and recombined.

* Efficient scenegraph-based design: the full extent of everything is represented "behind the scenes" in the scenegraph, and the relevant portion of that graph is actually visible.  For example, in a `TableView` or `TreeView` with 1000's of elements, the `Layout` just provides an offset based on (automatic) scrollbar(s), and visible elements render themselves and receive window events, while invisible elements do neither.  This results in high efficiency scrolling and visualization of even very large, complex scenes.

# Overall structure of 2D and 3D

Rendering in the 2D Gi is based on the SVG2 spec: https://www.w3.org/TR/SVG2/Overview.html, and renders directly to an Image struct (`Viewport2D`).

The 3D Gi is based on TBD (will be impl later) and renders directly into a `Viewport3D` offscreen image buffer (OpenGL for now, but with generalization to Vulkan etc).

Any number of such (nested or otherwise) Viewport nodes can be created and they are all then composted into the final underlying bitmap of the Window.

Within a given rendering parent (Viewport2D or Viewport3D), only nodes of the appropriate type (`GiNode2D` or `GiNode3D`) may be used -- each has a pointer to their immediate parent viewport (indirectly through a ViewBox in 2D)

There are nodes to embed a Viewport2D bitmap within a Viewport3D scene, and vice-versa.  For a 2D viewport in a 3D scene, it acts like a texture and can be mapped onto a plane or anything else.  For a 3D viewport in a 2D scene, it just composts into the bitmap directly.

The overall parent Window can either provide a 2D or 3D viewport, which map directly into the underlying pixels of the window, and provide the "native" mode of the window, for efficiency.

