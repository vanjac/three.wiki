three uses Python scripting. Scripts can be stored in the `scripts` directory of the [[game directory]] and run in the game by adding them to the `externalScripts` property of the [[World]]. They can also be embedded in Entity properties. Scripts by default have most of the important `threelib` modules already imported. The built in Sphinx documentation is a useful reference for the scripting interface - see the README.

# The World
`world` is a special variable available to scripts that is set to the current [[World|World]]. Through the world, you can add global python scripts, and links to script files in the [[game directory|Game-Directory]].

# Editor Objects
[[Objects created in the editor|List-of-Editor-Objects]] correspond with objects that are added to the World. Most of the time these are Entities (`threelib.sim.base.Entity`), which represent objects in 3d space with a position and rotation. Entities can have a parent and children - when the parent moves, the children move along with it. Look at the documentation of this class, and its superclass `threelib.sim.base.SimObject`, for more information.

There are 2 main types of objects in the editor: [[Meshes|Mesh]] and Points. Meshes take up space and can have materials assigned to their faces. Points are normally invisible to the player, but through the parent-child system they can control other objects, and you can assign custom scripts to them. See the [[List of Editor Objects|List-of-Editor-Objects]] page for a full list of object types, with more details.

There are various tools available in the editor to control the creation of Entities in the World. Setting the parents and children of objects (using the `Set Parent` button, see [[Editor Interface|Editor-Interface#general]]) will cause the same parent-child relationships to be set up in the game world.

# Properties
Through an object's properties (viewed by clicking `Properties` or pressing `Enter` and updated with `Update` / `u`, see [[Editor Interface|Editor-Interface#general]]) you can control the behavior of Entities generated from the objects. A list of properties common to all types of Entities is below. Look at the pages for [[specific editor objects|List-of-Editor-Objects]] for more properties specific to those objects.

- `position`: The position of the object in 3d space
- `rotation`: The orientation of the object about the X, Y, and Z axes
- `name`: The name of the object. If you assign a constructor, this name will be available as a variable to all scripts.
- `script`: A script that will be run before the Entity is created
- `constructor`: If provided, this will be used to create the entity. This should be a expression that returns an Entity. If not provided, a default one may be used instead.
- `templateName`: If set, the object will not be added to the world at the start. Instead a variable with this name will be set to the EditorObject. You can then add a copy of the object to the world at any time by calling `world.addObjects( [yourTemplateName] )`.

# Controller
`controller` is another special variable available to scripts, set to a `threelib.run.controller.GameController`. You can use this to restart the game or switch maps. The code below will switch to a map called "map1":

```
mapPath = getMap("map1") # a function from threelib.files - gets the path to a map
state = loadMapState(mapPath) # another threelib.files function
controller.setState(state)
```

# Default script
The included template [[game directory|Game-Directory]] (`gameDirTemplate`) has a `default.py` script with some useful utilities. You can look at the code for each of these and customize it for each game.
- `makePlayer()`: If you set the `constructor` property of a Point to `makePlayer()`, it will automatically be set as the main camera, and a first person player with controls and collision detection will be created.
- Click to use: When the left mouse button is pressed, the use function of the RayCollisionMesh the camera is looking at is called.