This is a work in progress. The tutorial is only supposed to get you started with a new game. After you complete it, go back to the [[Home|Home]] page and look through the rest of the documentation.

# Install three
Make sure three is fully installed. Check the [[installation instructions|Installation]] page.

# Create a game directory
You will need a [[game directory|Game-Directory]] for your game. Make a copy of the included `gameDirTemplate` directory, put it somewhere else and give it a new name. `gameDirTemplate` comes with some useful materials and scripts in it.

# Start a new map
In a terminal, navigate to the root of this repository and start the editor with a new map by typing `python3 three.py path/to/your/game/dir 1 -edit`. The `1` refers to the first map in [[maps.txt|Game-Directory]], which in `gameDirTemplate` is called `map1`. If everything worked, a window should open with some blue and green lines and text at the bottom.

# Flying
Right click to start flying. This is how you navigate through your map while you're editing it. Move your mouse cursor to look around, and use the `WASDQE` keys to fly. Click or press escape to stop flying. Try to get a good view of the X/Y/Z axes (colored red, green, and blue).

# Create a box
Click the `New Box` button to create a box. New objects are always created wherever the pink square is (it starts at the origin). The pink square will move around as you edit different parts of the map.

Immediately after creating the box the editor enters Adjust Mode. You can move the cursor (which is hidden) to move the newly created box along the X-Y plane. If you'd like to move it along different axes, type them; for example, type `YZ` to start moving along the Y-Z plane, or `ZZ` to only adjust the Z axis. Click to place the box and exit adjust mode.

The keyboard shortcut for creating a new box is `nb`. All toolbar buttons have shortcuts - if you hover over them the shortcut will appear at the bottom of the screen.

# Resize the box
Make sure the box is selected. You can click to select objects, or click the black background to deselect all objects. Objects turn transparent when they are selected.

The box is going to be a floor to walk on, so it should be long, wide, and short. Click `Resize` and press `Enter` to start resizing the object. This also uses Adjust Mode, so you can type different axes to scale them individually. Make the box long on the X and Y axes and short on the Z axis.

# Create a point
We're going to create a point for the player start position. Click `New Point` to create a New Point and enter Adjust Mode to move it. Like boxes, points are created wherever the pink square is.

Position the point above the floor. The point represents the [[camera]], so it should be at or above eye level so the player lands on the box and doesn't fall through it. The simulated player's eye level is 17 units above its feet by default (the units are decimeters, but you can change all this through [[scripting]]), so place the point 17 units or more above the box. At the bottom of the screen is the Status Bar, which will show the position of the point as you move it - you can press `r` to toggle between "absolute" coordinates and "relative" coordinates, which are relative to where you started moving it from.

# Create a player
The point doesn't do anything yet. Click `Properties` or press `Enter` to open the point's [[properties|propsTemp.txt]] - they should open in a text editor. Change the line `constructor=` to `constructor=makePlayer()`. Then save the file, close it, and Click `Update` in the editor (or press `u`) to update the Properties of the object.

The `constructor` line is supposed to be Python code that returns an Entity. `makePlayer()` is one of the functions that comes with the included script in `gameDirTemplate` - it automatically adds keyboard/mouse controls and has default values for some properties of the player. See the [[Scripting|Scripting]] page for more info.

# Try the game
First, save the map. The editor will *NOT* warn you if you have unsaved changes. Click `Save` to save.

Close the window, and in the terminal type `python3 three.py path/to/your/game/dir 1`. This is the same command that you used to start the editor, but without the `-edit` flag, so it will start the game instead. If everything worked you should be able to look with the mouse, walk on the floor that you created with the `WASD` keys, fall off the floor, and jump using the Space bar.

While you are in the game, the mouse is hidden. Press Escape to show the mouse; click in the game window to hide it again. When you are done press Escape and close the window.

For more information, check the links at the [[Home]] page.