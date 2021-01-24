# HUD

On the screen you will see:
- A framerate count in the top left corner
- A status bar on the bottom (see [Status bar](#status-bar))
- Mini-axes in the bottom right corner. These show the direction you are currently looking, even when the real axes aren't visible. Red is X, green is Y, and blue is Z (Z is up).
- A pink square showing where new objects will be created
- A toolbar on the right side

When you select an object some more indicators will appear:
- A green square, showing the origin of the object
- A green line, showing the forward vector of the object
- A pink line to the object's parent, if it exists
- Light-blue lines to the object's children, if any

## Status bar

The status bar has two lines. The first shows logging and important messages (the same that are printed to the terminal). The second has information about the currently selected objects:
- The number of objects selected
- Information about the selected object
  - For objects, the type, name, position (`Pos`), rotation (`Rot`), and dimensions (`Dim`) of the object
  - For faces, the material name, and its translation (`Shift`), rotation, and scale
  - For vertices, the position of the vertex
- The keyboard shortcut for any toolbar button you hover over
- The current command being typed, if it is more than a single keystroke
- Occasionally additional instructions

When in adjust mode (see [Adjust Mode](#adjust-mode)), the status bar will show:
- The values of the X, Y, and Z axes. If in relative mode, these will be relative to the starting position; if in absolute mode, these will be absolute numbers.
- The two selected axes to adjust
- The grid size
- `Snap` if grid snapping is enabled, `Free` otherwise
- Whether axis lock is enabled

# General controls
- `Esc` to cancel any operations
- Right click, then use the mouse and `WASDQE` keys to fly around. Use the mouse wheel or `-`/`=` keys to control fly speed (mouse wheel doesn't work on Mac).
- Left click to select objects; hold shift to select multiple. Hold ctrl to select behind current selected objects.

# Toolbar

The panels and buttons shown in the toolbar change depending on what you have selected. All buttons have an associated keyboard shortcut - you can hover over any button and its shortcut will appear in the status bar at the bottom of the screen.

Press `Esc` to cancel any operations.

## General
- `Save` to save the map to the same file you opened it from
- `Objects`, `Faces`, and `Vertices` to switch between object, face, and vertex select mode
- `Select None` or `Select All` to select all or no objects/faces/vertices in the map
- `Properties` (shortcut `Enter`) to edit the properties of selected objects using your default text editor. See the [[propsTemp.txt|propsTemp.txt]] page for a description of the syntax. When you are finished editing properties and have saved the file, press `Update` with the same objects selected to update their properties. If nothing is selected world properties will be edited. See the [[Scripting|Scripting]] page for more information on properties.

## New
Clicking any of these buttons will create a new object at the specified location (marked by the pink square), and enter translate-adjust mode to move it (see [Adjust Mode](#adjust-mode)).

- `Box` to create a new [[box mesh|Mesh]]
- `Point` to create a new point and enter translate-adjust mode to move it. See the [[Scripting|Scripting]] page for more information on Points.
- `Light`, `Direction`, or `Spot` to create a new light point, directional light, or spot light. See the [[Lighting|Lighting]] page.
- `Import Mesh` to import a mesh from a 3d model file. After clicking this button or typing the shortcut you must enter the path to the file, relative to `meshes` subdirectory of the [[game directory|Game-Directory]], and press `Enter`. The file extension should not be given. Even if you are on Windows you must use `/` as a path separator and match the case of the file name. Currently only `.obj` files can be imported.

## Adjust
This panel appears when you have something selected.

- `Translate` to enter translate adjust mode for the selected objects (see [Adjust Mode](#adjust-mode))
- `Origin` to adjust the origins of selected objects in adjust mode
- `Rotate` to enter rotate adjust mode
- `Resize` to enter resize adjust mode, which changes the dimensions of the selected object(s). After clicking this button or typing the shortcut, you can type any of the letters `nsewtb` (North South East West Top Bottom), before pressing `Enter` to start resizing. With these letters you can choose to resize in just one direction along an axis.
- `Scale` to enter scale adjust mode. You can use the same direction letters as in Resize.

## Objects
This panel appears when you have objects selected.

- `Delete` to delete the selected objects (shortcut `Backspace`)
- `Duplicate` to duplicate the selected objects and enter translate-adjust mode to move them (see [Adjust Mode](#adjust-mode))
- `Set Parent` to set the parent of selected objects. The most recently selected object will become the parent for the rest. See the [[Scripting|Scripting]] page for more information on parents and children.
- `Clear Parent` to remove the parents for all of the selected objects
- `Parent` to select the parents of the selected objects. `+` to add to the existing selection.
- `Children` to select the children of the selected objects. `+` to add to the existing selection.

## Solid
This panel appears when you have meshes selected.

- `Clip` to "clip" the selected meshes, using a plane to slice them into 2 halves. Adjust mode is used to set a point on the clip plane, followed by the normal of the plane.
- `Carve` to use the selected meshes to "carve" into all other meshes

## Faces
This panel appears when you have faces or meshes selected.

- `Extrude` to enter adjust mode to extrude the selected faces. If objects are selected, all faces will be extruded and the original object will be deleted afterwards.
- `Paint` to "paint" the current material on the selected faces or objects
- `Set` to choose the current material. After clicking this button or typing the shortcut you must enter the path to the file, relative to `materials` subdirectory of the [[game directory|Game-Directory]], and press `Enter`. The file extension should not be given. Even if you are on Windows you must use `/` as a path separator and match the case of the file name. Textures can sometimes take a while to transfer to OpenGL, during which the editor will be unresponsive. See the [[Materials|Materials]] page for more information on materials and textures.
- `Set` and then `Enter` without a file path to reload the current material's texture. Everything with that material will be updated.
- `Translate`, `Rotate`, or `Scale` to enter translate, rotate, or scale adjust mode to align the face's material in 2 dimensions

## Vertices
This panel appears when you have exactly two vertices selected.

three is designed to work with only closed, "solid" meshes. This means that you can't delete faces or create a "hole" in the mesh. Using only the built-in editing tools it should be very difficult to create non-solid mesh, but if you do note that some of the mesh editing tools will not work properly with non-solid meshes.

- With the two vertices of an edge selected, `Divide Edge` to divide the edge with a new vertex
- With two vertices of an edge selected, `Join Vertices` to merge the second with the first
- With two vertices selected that are on the same face but not the same edge, `Make Edge` to divide that face with an edge connecting them
- With two vertices of an edge selected that divides two coplanar polygons, `Combine Faces` to merge the polygons and remove the edge

# Adjust Mode

Adjust mode is used to translate, rotate, and scale objects. It has a completely different set of keyboard commands.

- Move the mouse to move, rotate, or scale objects
- `x` `y` and `z` to select the x, y, and z axes for adjusting. The mouse only has two axes so you can only be adjusting two at a time. The last two letters you type are the axes you are adjusting - if you type the same letter twice, you only adjust one axis.
- Left click or `Enter` to confirm and exit adjust mode
- `Esc` to cancel
- `[` and `]` to increase / decrease the grid size. The grid is different for translating, rotating, and scaling.
- `g` followed by a number and `Enter` to manually set the grid size
- `s` to toggle Snap to grid. The grid is relative, so if you are already off the grid you will continue to be off the grid, but you will still move in grid size increments.
- `a` to move to the nearest, Absolute grid point for the selected axes
- `o` to jump to the Origin
- `c` to jump to the Object Creation Position (pink square)
- A number or math expression, terminated by an `x` `y` or `z`, to set the value of a certain axis.
- `r` to toggle Relative / absolute coordinates when entering axis values. Relative coordinates are relative to the starting position. Absolute is relative to the origin.
- `l` to toggle Axis Lock. When this is enabled, adjustments are made using only horizontal movement of the mouse, and they change all axes at once.
