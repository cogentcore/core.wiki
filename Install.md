The GoGi toolkit can be installed using standard Go procedures, **but there are platform-specific dependencies listed by OS in the sections below**.

# Install Go

To install Go itself, see:  https://golang.org/doc/install   --   **MUST BE version 1.11 or higher**

# Go Modules

Recent versions of Go have switched to using the modules system by default, and you probably want to turn that back off before building.  Here's some links to information about modules:

* https://blog.golang.org/using-go-modules
* https://github.com/golang/go/wiki/Modules

Basically, they provide a nice way to *guarantee* (as much as is possible) that a given version of a software package will build and work, by specifying all the versions of all of the dependencies of that package that enable it to build and work properly.  However, the downside is that this only works for a "frozen" version tagged snapshot of the package, and *not necessarily for the current GitHub version*.  Also, it installs all of the dependencies in a secret hiding location, making it hard to see and use all that other source code.  We regularly update the `go.mod` modules information for all of the `GoKi` packages, *but only when a new version is released*.  If using modules, you generally must use that tagged version and not the current HEAD version on GitHub (i.e., `git checkout <version>` e.g., `git checkout v1.0.0`)

The non-module version of Go just installs all the code under the single master `~/go/src/github.com/...` (i.e., `GOPATH`) tree, and it is easy to find everything there.  However, that is always the current bleeding-edge version of the code, which generally works but sometimes may not.  The instructions etc here all assume that you've got the non-module install.

To turn modules off, add this line to your `~/.bashrc` or `~/.bash_profile` or whatever is run when your shell starts:

```bash
export GO111MODULE=off
```

you can also make aliases to toggle this on and off if you want to switch between modes.

# Getting and Building GoGi

*IMPORTANT:* only the `main` packages in `examples` have all the dependencies, per platform, so you'll want to do the install in one of them -- here we use `examples/widgets`

* get the source overall:
```bash
$ go get github.com/goki/gi    # ignore warnings about no go files, etc.
```

* Go to the `examples/widgets` directory and make sure all dependencies are installed (and updated)
```bash
$ cd ~/go/src/github.com/goki/gi/examples/widgets    # use `$GOPATH` instead of `~/go` if you have that set
$ go get [-u] ./...    # the -u may be needed but will take a lot longer -- try without first..
```

* *Important*: __IGNORE__ any error messages you see from `go get` (including "no go files..") -- the only thing that matters is what happens with go build!  get somehow gets confused with a few things..

* Build the app:
```bash
$ go build
```

* There is also a `Makefile` with `build` `install` targets

# Dependencies and `go mod`

All the dependencies are listed in the [go.mod](https://github.com/goki/gi/blob/master/go.mod) file.

## GoPi

`giv.TextBuf` and `giv.TextView` support syntax highlighting, which now uses the [GoPi](https://github.com/goki/pi) interactive parser where available, and falls back on [Chroma](https://github.com/alecthomas/chroma) for other languages.  GoPi only depends on [GoKi](https://github.com/goki/ki) (for the Ki tree type), and to prevent circular module-level dependencies, it hosts the `filecat` mimetype and supported file type package, and the core `complete` completion code.  There is also a `PiView` GUI for creating / editing GoPi parsers, which is in the `gide/piv` sub-package, and depends on all of GoGi and [Gide](https://github.com/goki/gide).

# Mac

* Must use MacOS version 10.12 (Sierra) or higher!

## MacOs Mojave (10.14)

If you get any errors about not being able to find include files such as `gl3.h` or `stdlib.h`, e.g.,:
```
In file included from ../../../../../golang.org/x/mobile/gl/work.go:28:
./work.h:22:10: fatal error: 'OpenGL/gl3.h' file not found
#include <OpenGL/gl3.h>
```

Then first make sure you have xcode installed:
```
> xcode-select --install
```

and then you need to run this to install the header files in standard places:

```
> open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg
```

## ld undefined symbols error (anaconda conflict)

If you get errors like this:

```bash
ld: warning: ld: warning: ignoring file /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.14.sdk/usr/lib/libpthread.tbd, file was built for unsupported file format ( 0x2D 0x2D 0x2D 0x20 0x21 0x74 0x61 0x70 0x69 0x2D 0x74 0x62 0x64 0x2D 0x76 0x33 ) which is not the architecture being linked (x86_64): /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.14.sdk/usr/lib/libpthread.tbd
ignoring file /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.14.sdk/usr/lib/libSystem.tbd, file was built for unsupported file format ( 0x2D 0x2D 0x2D 0x20 0x21 0x74 0x61 0x70 0x69 0x2D 0x74 0x62 0x64 0x2D 0x76 0x33 ) which is not the architecture being linked (x86_64): /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.14.sdk/usr/lib/libSystem.tbd
Undefined symbols for architecture x86_64:
"___stack_chk_fail", referenced from:
 _x_cgo_init in _x004.o
 __cgo_sys_thread_start in _x004.o
"___stack_chk_guard", referenced from:
 _x_cgo_init in _x004.o
...
```

See this bug report for fixes: https://github.com/golang/go/issues/29597

# Linux

As of 4/2019 (3D and glfw update), you need to install these dependencies on Ubuntu / Debian:

```bash
sudo apt-get install libgl1-mesa-dev xorg-dev
```

For CentOS / Fedora:

```bash
sudo dnf install libX11-devel libXcursor-devel libXrandr-devel libXinerama-devel mesa-libGL-devel libXi-devel
```

See https://github.com/go-gl/glfw for more info.  The good news is that this now works on Wayland! :)

## Installing Go itself

The [standard install](https://golang.org/doc/install) involves a tar file and also requires setting a custom PATH variable.

On Ubuntu, you can install the most recent go packages using `apt-get`: https://github.com/golang/go/wiki/Ubuntu -- but this still requires a custom PATH, and actually seems like more work and complexity than using the standard tar install.

Here's a way to install so you don't need to add a custom PATH:
```bash
$ sudo su
$ cd /usr/lib
$ rm go  # in case you've done this already and have a symlink
$ tar -xzf <path-to-downloaded-go-tar-file>  # creates /usr/lib/go 
$ mv go go-1.12  # replace 1.12 with current version
$ ln -s go-1.12 go   # keep it flexible and allow multiple versions to be there
```

The first time you do this, you can link the go bins to /usr/bin -- don't need to do again when updating version:
```bash
$ sudo su
$ cd /usr/bin
$ rm go gofmt godoc  # just in case
$ ln -s ../lib/go/bin/* .
```

## VirtualBox VM Mesa OpenGL Driver

As of 4/2019, VirtualBox 6.0 on a Mac host with an Ubuntu VM only supports OpenGL version 2.1, whereas the new 3D / glos (glfw) drivers require 3.3 (released in 2010 already!).  Thus, use on this platform requires using the Mesa software drivers, which do support 3.3.  To get the system to use these software drivers, you just need to change the library linking path to favor the standard /usr/lib location over the `/var/lib/VBoxGuestAdditions/lib/libGL.so.1` library that runs the old but hardware accelerated OpenGL.  This runs pretty slow but is acceptable for testing.

```bash
$ export LIBGL_ALWAYS_SOFTWARE=1  # may not be needed but anyway..
$ export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu
$ ldd gi3d  # in gi/examples/gi3d -- replace whatever app here -- should show libGL from above path
$ glxinfo | more # should show something like below:
...
OpenGL renderer string: llvmpipe (LLVM 7.0, 256 bits)
OpenGL core profile version string: 3.3 (Core Profile) Mesa 18.2.8
OpenGL core profile shading language version string: 3.30
...
```

# Windows

Because we're now using cgo on Windows to get 3D working, you need a mingw compatible `gcc` installed.  If the standard installation instructions work, then you're good to go!

If you get the following error during build:

```bash
cc1.exe: sorry, unimplemented: 64-bit mode not compiled in
```

Then installing this: http://tdm-gcc.tdragon.net/  seems to work, per this [reddit thread](https://www.reddit.com/r/golang/comments/60xr8t/how_to_get_cgo_to_work_on_windows_64_bit/).  After install, you may need to run this to set the path variables to use this version of gcc:

```bash
$ cd C:\TDM-GCC-64
$ mingwvars.bat
```

 
