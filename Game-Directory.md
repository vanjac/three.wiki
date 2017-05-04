Game directories contain all the data needed for a complete game, including maps, textures, materials, and scripts. A sample game directory with some useful materials is included in the `gameDirTemplate` directory.

Even if you are on Windows, all paths used in three must use `/` as a path separator, and must match the case of the file names.

The structure of the game directory:
- [[materials|Materials]] folder: Contains material files (any image file). These can be nested in subdirectories.
- [[scripts|Scripting]] folder: Contains Python 3 script files (`.py`). Scripts are added to the world through the [[externalScripts|Scripting#for-the-world]] property.
  - `default.py`: The [[externalScripts|Scripting#for-the-world]] property starts with this script for all maps.
- `meshes` folder: This is where the editor searches for 3d models (like `.obj` files) to import as meshes.
- [[audio]] folder: Contains sound files
- `maps` folder: Contains map files created by the editor (no extension).
- `maps.txt`: A text file that lists all of the maps in the final game, in order, one map name per line. Map names are paths relative to the `maps` directory. Having a map listed here allows you to reference it by its number (starts at 1) instead of its name. The list doesn't need to include all maps.
- [[config.ini]]: Game configuration, including camera settings and controls
- [[propsTemp.txt|propsTemp.txt]]: A temporary file created by the editor for editing properties of objects using your default text editor.
