Overlays can be used to create [HUD's](https://en.wikipedia.org/wiki/HUD_(video_gaming)) and other effects.

To create an overlay you need a [[Point|Scripting]] object with the name `overlaycam`. Any [[Meshes|Mesh]] with this point set as their [[Parent|Scripting]] will be drawn on top of everything else. The "overlaycam" must point at a mesh for it to be visible.

Unlike the main camera, the overlay camera doesn't use perspective projection (objects that are farther away will appear the same size). Right now the range of the overlay camera is fixed at 64 units above and below the point - anything outside of this box will not be visible. The horizontal range of the camera depends on the size of the game window.