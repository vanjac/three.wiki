In the editor, meshes are represented by `threelib.edit.objects.SolidMeshObject`. Create them with the `New Box` button, or import them from a file (relative to the `meshes` subdirectory of the [[game directory|Game-Directory]]) with the `Import Mesh` button - see [[Editor Interface]] for details..

Meshes created in the editor generate:
- An [[entity|Scripting]] with optional scripts
- Optionally a `threelib.sim.graphics.RenderMesh` as a child of the entity, allowing the mesh to be visible in the game.
- Optionally a `threelib.sim.playerPhysics.CollisionMesh` as a child of the entity, allowing the player to walk on and collide with the mesh.
- Optionally a `threelib.sim.rayCollision.RayCollisionMesh` as a child of the entity, allowing ray collision tests like the player "use" button to collide with the object.

# Properties of meshes
Meshes have [[the same properties for scripting as Points|Scripting#properties]].

- `generateVisibleMesh`: Whether a `threelib.sim.graphics.RenderMesh` should be created as a child of the Entity, allowing the mesh to be visible in the game.
- `visible`: Whether the RenderMesh should be drawn. This value can change during the game.
- `staticVisibleMesh`: If True, the RenderMesh will never change (it can still move and rotate, but vertices and texture coordinates can't change). When this is True the mesh can be drawn *much* more efficiently.

- `generateCollision`: Whether a `threelib.sim.playerPhysics.CollisionMesh` should be created as a child of the Entity, allowing the player to walk on and collide with the mesh.
- `collisionEnabled`: Whether collision is enabled for the CollisionMesh. This value can change during the game.
- `isSolid`: Whether the CollisionMesh should block player movement. If False, the player can move through the object (`floorStartTouchAction` will be called when it starts touching the object and `floorEndTouchAction` when it stops).
- `floorStartTouchAction`: Python code that is called when the player starts walking on this object. The variable "self" will hold the parent entity of this mesh.
- `floorEndTouchAction`: Python code that is called when the player stops walking on this object. The variable "self" will hold the parent entity of this mesh.
- `ceilingCollideAction`: Python code that is called when the player's head hits this object. The variable "self" will hold the parent entity of this mesh.
- `wallCollideAction`: Python code that is called when the player tries to walk into the side of this object

- `generateRayCollision`: Whether a `threelib.sim.rayCollision.RayCollisionMesh` should be created as the child of the entity, allowing [[ray collision]] tests like the player "use" button to collide with the object.
- `rayCollisionEnabled`: Whether ray collision is enabled for the RayCollisionMesh. This value can change during the game.
- `useAction`: The action that should be run when the player looks towards the RayCollisionMesh for this object and pressed the "use" button. This is not built in to the editor, but expected to be added in script using ray collision. The variable "self" will hold the parent entity of this mesh.
