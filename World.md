The World contains all the objects in the game, including visible meshes, collision, lighting, etc. In the editor, it is represented by `threelib.edit.base.WorldObject`, and in the game it is represented by `threelib.world.World`. `world` is a special variable available to scripts that is set to the current world. Look at the documentation for this object for useful utility functions.

# World Properties
You can access the world properties by clicking the `Properties` button or pressing `Enter` when nothing is selected. Click `Update` or press `u` to apply changes. See [[Editor Interface|Editor-Interface#general]].
- `script`: A script to be run before the world is built
- `externalScripts`: A list of script names, separated by commas, to also be run before the world is built. The names are relative to the `scripts` subdirectory of the [[game directory|Game-Directory]], and should not have extensions. The `default` script is added by default.