The built in Sphinx documentation is a useful reference for the scripting interface - see the README.

# The World
The game world is represented by a `threelib.world.World` object. `world` is a special variable available to scripts that is set to the current World. Look at the documentation for this object for useful utility functions.

# Editor Objects
Objects created in the editor correspond to objects that are added to the World. Most of the time these are Entities (`threelib.sim.base.Entity`), which represent objects in 3d space with a position and rotation. Entities can have a parent and children - when the parent moves, the children move along with it. Look at the documentation of this class, and its superclass `threelib.sim.base.SimObject`, for more information.

There are various tools available in the editor to control the creation of Entities. Setting the parents and children of objects (using the `t` command and others, see [[Editor Interface|Editor-Interface#general]]) will cause the same parent-child relationships to be set up in the game world.

There are 2 main types of objects in the editor: Meshes and Points. Points are normally invisible to the player, but through the parent-child system they can control other objects, and you can assign custom scripts to them.

Through an object's properties (viewed by pressing `Enter` and updated with `u`, see [[Editor Interface|Editor-Interface#general]]) you can control the behaviour of Entities generated from the objects. A list of properties is below.

# Properties

## For all types of objects

- `position`: The position of the object in 3d space
- `rotation`: The orientation of the object about the X, Y, and Z axes
- `name`: The name of the object. If you assign a constructor, this name will be available as a variable to all scripts.
- `script`: A script that will be run before the Entity is created
- `constructor`: If provided, this will be used to create the entity. This should be a expression that returns an Entity. If not provided, a default one may be used instead.

## For mesh objects

- `generateVisibleMesh`: Whether a `threelib.sim.graphics.RenderMesh` should be created as a child of the Entity, allowing the mesh to be visible in the game.
- `visible`: Whether the RenderMesh should be drawn. This value can change during the game.

- `generateCollision`: Whether a `threelib.sim.playerPhysics.CollisionMesh` should be created as a child of the Entity, allowing the player to walk on and collide with the mesh.
- `collisionEnabled`: Whether collision is enabled for the CollisionMesh. This value can change during the game.
- `isSolid`: Whether the CollisionMesh should block player movement. If False, the player can move through the object (`floorStartTouchAction` will be called when it starts touching the object and `floorEndTouchAction` when it stops).
- `floorStartTouchAction`: Python code that is called when the player starts walking on this object
- `floorEndTouchAction`: Python code that is called when the player stops walking on this object
- `ceilingCollideAction`: Python code that is called when the player's head hits this object
- `wallCollideAction`: Python code that is called when the player tries to walk into the side of this object

- `generateRayCollision`: Whether a `threelib.sim.rayCollision.RayCollisionMesh` should be created as the child of the entity, allowing ray collision tests like the player "use" button to collide with the object.
- `rayCollisionEnabled`: Whether ray collision is enabled for the RayCollisionMesh. This value can change during the game.
- `useAction`: The action that should be run when the player looks towards the RayCollisionMesh for this object and pressed the "use" button. This is not built in to the editor, but expected to be added in script using ray collision.

## For the world

- `script`: A script to be run before the world is built
- `externalScripts`: A list of script names, separated by commas, to also be run before the world is built. The names are relative to the `scripts` subdirectory of the [[game directory|Game-Directory]], and should not have extensions. The `default` script is added by default.

# The camera
The camera is a special Entity in the game world - it points towards the view that is shown on the screen. You can create one by making a Point in the editor and giving it the name `cam`, optionally with extra scripts. By default, an Entity at the origin facing positive-X is used.

# Default script
The included template [[game directory|Game-Directory]] (`gameDirTemplate`) has a `default.py` script with some useful utilities. You can look at the code for each of these and customize it for each game.
- `makePlayer()`: If you set the `constructor` property of a Point to `makePlayer()`, it will automatically be set as the main camera, and a first person player with controls and collision detection will be created.
- Click to use: When the left mouse button is pressed, the use function of the RayCollisionMesh the camera is looking at is called.
