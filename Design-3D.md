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


