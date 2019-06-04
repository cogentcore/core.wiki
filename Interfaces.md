# Interfaces

## gi.Labeler and gi.SliceLabeler in `gi/labeler.go`

`Label()` method is used to get a GUI-friendly label for any type (e.g., by returning a Name field etc).

for `SliceLabeler` it has an idx arg, for given slice index to return label for.

## gi.Clipper and gi.DragNDropper in `gi/clipper.go`

Clipper defines the basic `Copy` `Cut` and `Paste` method interface

DragNDropper defines `Drop` and `Dragged` methods

## gi.Updater in `gi/updater.go`

`Update()` method is called after any type value is changed (e.g., a struct field) from GUI action (e.g., when that type is being viewed by a `giv` *View widget).

## gi.Completer in `gi.complete.go`

`SetCompleter` method called to set the completion function for a type -- used for `complete` tag -- see [[Tags]].

## gi.Styler

`Style() *Style` method returns Style for gui element

## gi.Painter

`Paint() *Paint` method returns Paint for gui element



