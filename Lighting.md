Lights are used to illuminate the geometry of the game world. Without lights everything will be fully lit.

three currently supports lights but not shadows. Lights are also only applied to the vertices of faces - faces above a certain area (by default 144, can be changed with `world.renderMeshSubdivideSize`) will be automatically subdivided for more realistic lighting.

There are three types of lights. They can be created with the `Light`, `Direction`, and `Spot` buttons on the `New` panel. (see the [[Editor Interface|Editor-Interface]] page for details):
- Directional lights represent lights that are positioned an infinite distance away. Their position in the editor doesn't matter.
- Positional lights emit light from a single point in all directions. Their direction in the editor doesn't matter.
- Spot lights emit light from a single point in a certain direction. The light spreads out in a cone shape.

In the editor, lights are represented by `threelib.edit.objects.DirectionalLightObject` and `PositionalLightObject` and `SpotLightObject`. In the game they are represented by `threelib.sim.lighting.DirectionalLight` and `PositionalLight` and `SpotLight`. In the game [[World|World]], lights are stored in the `directionalLights`, `positionalLights`, and `spotLights` lists - see the `threelib.world.World` documentation.

# Properties of lights
Lights are Points, so they have [[the same properties for scripting as Points|Scripting#properties]].

## All lights
- `ambient` `diffuse` and `specular`: The colors of the light, in the form of `(r, g, b)`. The 3 ambient/diffuse/specular components determine how objects reflect the light - [here](https://www.quora.com/What-is-the-difference-between-Ambient-Diffuse-and-Specular-Light-in-OpenGL) is more info.

## Positional and Spot Lights
- `attenuationConstant` `attenuationLinear` and `attenuationQuadratic`: The constant, linear, and quadratic attenuation of the light. These factors determine how the light's intensity decays for objects farther away from the light. The intensity is calculated with `1 / (constant + linear * distance + quadratic * (distance ** 2))`.

## Spot Lights
- `cutoff`: Half the angle of the spot light cone, in degrees.
- `exponenet`: A value from 0 to infinity - higher values have the light more concentrated in the center of the cone and less on the edges. 0 means equal illumination throughout the cone.
