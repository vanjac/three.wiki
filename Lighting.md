Lights are used to illuminate the geometry of the game world. Without lights nothing will be visible.

three currently supports lights but not shadows. Lights are also only applied to the vertices of faces, so large faces will have unrealistic lighting.

There are three types of lights (see the [[Editor Interface|Editor-Interface]] page for how to create them):
- Directional lights represent lights that are positioned an infinite distance away.
- Positional lights emit light from a single point in all directions
- Spot lights emit light from a single point in a certain direction. The light spreads out in a cone shape.

# Properties of lights
Lights are Points, so they have [[the same properties for scripting as Points|Scripting#Properties]].

TODO: describe properties of lights