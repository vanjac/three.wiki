To create a sky, you need:

- A [[Point|Scripting]] object with the name `skycam`. The direction it faces doesn't matter.
- A [Skybox](https://en.wikipedia.org/wiki/Skybox_(video_games)) texture, split into 6 different square textures for the 6 sides of the box.
- 6 [[Meshes|Mesh]] forming a box centered around the "skycam" point, and textured with each of the skybox textures so that if you look from the viewpoint of the skycam, it looks like a sky. In order for the sky to work, the "skycam" point should be set as the [[parent|Scripting]] for each of the meshes.