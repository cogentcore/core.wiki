The GoGi toolkit can be installed entirely using standard go procedures.  Here's some info:

*IMPORTANT:* only the `main` packages in `examples` have all the dependencies, per platform, so you'll want to do the install in one of them -- here we use `examples/widgets`

* Install Go itself:  https://golang.org/doc/install

* get the source overall:
```bash
> go get github.com/goki/gi    # ignore warnings about no go files, etc.
```

* Go to the `examples/widgets` directory and make sure all dependencies are installed (and updated)
```bash
> cd ~/go/src/github.com/goki/gi/examples/widgets    # use `$GOPATH` instead of `~/go` if you have that set
> go get [-u] ./...    # the -u may be needed but will take a lot longer -- try without first..
```

* *Important*: __IGNORE__ any error messages you see from `go get` (including "no go files..") -- the only thing that matters is what happens with go build!  get somehow gets confused with a few things..

* Build the app:
```bash
> go build
```

* There is also a `Makefile` with `build` `install` targets

# Dependencies and `go mod`

We are now supporting the `go mod` [modules](https://github.com/golang/go/wiki/Modules) -- all the dependencies are listed in the [go.mod](https://github.com/goki/gi/blob/master/go.mod) file.

So far, our dependencies are not doing anything incompatible with non-mod Go (we eliminated one that was) so it should work without explicit go mod support (in version 1.11+).

## GoPi

`giv.TextBuf` and `giv.TextView` support syntax highlighting, which now uses the [GoPi](https://github.com/goki/pi) interactive parser where available, and falls back on [Chroma](https://github.com/alecthomas/chroma) for other languages.  GoPi only depends on [GoKi](https://github.com/goki/ki) (for the Ki tree type), and to prevent circular module-level dependencies, it hosts the `filecat` mimetype and supported file type package, and the core `complete` completion code.  There is also a `PiView` GUI for creating / editing GoPi parsers, which is in the `gide/piv` sub-package, and depends on all of GoGi and [Gide](https://github.com/goki/gide).

# Mac

* Must use MacOS version 10.12 (Sierra) or higher!

* You may get a bunch of warnings about "text-based stub file... libraries out of sync" -- these appear to be harmless and can safely be ignored.  This appears to be a particular problem with recent xcode versions and no obvious remedy is currently available.

# Linux

As of 4/2019 (3D and glfw update), you need to install these dependencies:

```bash
sudo apt-get install libgl1-mesa-dev xorg-dev
```

* Currently, GoGi only works on X11, not Wayland.  You should use the X server under Wayland to run it.  Here is the issue tracking this: https://github.com/goki/gi/issues/208

* this is how you can install the most recent go packages using `apt-get`: https://github.com/golang/go/wiki/Ubuntu
