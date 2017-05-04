The built in Sphinx documentation is a useful reference for the scripting interface - see the README.

Scripts by default have many of the important `threelib` modules already imported.

# The World
`world` is a special variable available to scripts that is set to the current [[World|World]]. Through the world, you can add global python scripts, and links to script files in the [[game directory|Game-Directory]].

# Editor Objects
[[Objects created in the editor|List-of-Editor-Objects]] correspond to objects that are added to the World. Most of the time these are Entities (`threelib.sim.base.Entity`), which represent objects in 3d space with a position and rotation. Entities can have a parent and children - when the parent moves, the children move along with it. Look at the documentation of this class, and its superclass `threelib.sim.base.SimObject`, for more information.

There are 2 main types of objects in the editor: Meshes and Points. Meshes take up space and can have materials assigned to their faces. Points are normally invisible to the player, but through the parent-child system they can control other objects, and you can assign custom scripts to them. See the [[List of Editor Objects|List-of-Editor-Objects]] page for a full list of object types, with more details.

There are various tools available in the editor to control the creation of Entities. Setting the parents and children of objects (using the `t` command and others, see [[Editor Interface|Editor-Interface#general]]) will cause the same parent-child relationships to be set up in the game world.

Through an object's properties (viewed by pressing `Enter` and updated with `u`, see [[Editor Interface|Editor-Interface#general]]) you can control the behavior of Entities generated from the objects. A list of properties is below. Look at the pages for [[specific editor objects|List-of-Editor-Objects]] for more properties for those objects.

# Properties
Common properties for all types of objects.
- `position`: The position of the object in 3d space
- `rotation`: The orientation of the object about the X, Y, and Z axes
- `name`: The name of the object. If you assign a constructor, this name will be available as a variable to all scripts.
- `script`: A script that will be run before the Entity is created
- `constructor`: If provided, this will be used to create the entity. This should be a expression that returns an Entity. If not provided, a default one may be used instead.
- `templateName`: If set, the object will not be added to the world at the start. Instead a variable with this name will be set to the EditorObject. You can then add a copy of the object to the world at any time by calling `world.addObjects( [yourTemplateName] )`.

# The camera
The camera is a special Entity in the game world - it points towards the view that is shown on the screen. You can create one by making a Point in the editor and giving it the name `cam`, optionally with extra scripts. By default, an Entity at the origin facing positive-X is used.

# Default script
The included template [[game directory|Game-Directory]] (`gameDirTemplate`) has a `default.py` script with some useful utilities. You can look at the code for each of these and customize it for each game.
- `makePlayer()`: If you set the `constructor` property of a Point to `makePlayer()`, it will automatically be set as the main camera, and a first person player with controls and collision detection will be created.
- Click to use: When the left mouse button is pressed, the use function of the RayCollisionMesh the camera is looking at is called.
