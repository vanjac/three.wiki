This is a work in progress. You should probably just ignore this page for now.

# Install three
Make sure three is fully installed. Check the [[installation instructions|Installation]] page.

# Create a game directory
You will need a [[game directory|Game-Directory]] for your game. Make a copy of the included `gameDirTemplate` directory, put it somewhere else and give it a new name. `gameDirTemplate` comes with some useful materials and scripts in it.

# Start a new map
Navigate to the root of this repository and start the editor with a new map by typing `python3 three.py path/to/your/game/dir 1 -edit`. The `1` refers to the first map in [[maps.txt|Game-Directory]], which in `gameDirTemplate` is called `map1`. If everything worked, a window should open with some blue and green lines and text at the bottom.

Make sure to keep the terminal window that you used to start three open and visible. Errors and important messages will be printed here, so check it occasionally.

# Flying
Right click to start flying. This is how you navigate through your map while you're editing it. Move your mouse cursor to look around, and use the `WASDQE` keys to fly. Click or press escape to stop flying. Try to get a good view of the X/Y/Z axes (colored red, green, and blue).

# Create a box
Type `nb` while not flying to create a New Box. New objects are always created wherever the pink square is (it starts at the origin). The pink square will move around as you edit different parts of the map.

Immediately after creating the box the editor enters Adjust Mode. You can move the cursor (which is hidden) to move the newly created box along the X-Y plane. If you'd like to move it along different axes, type them; for example, type `YZ` to start moving along the Y-Z plane, or `ZZ` to only adjust the Z axis. Click to place the box and exit adjust mode.


I will add more later...