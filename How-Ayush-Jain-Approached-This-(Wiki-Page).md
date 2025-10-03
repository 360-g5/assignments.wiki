The shader pipeline needed a test to confirm that textures were applied correctly on 3D meshes.

Fix:
> Created a custom fragment() shader in Godot Shader Language.
> Attached it to a cube via ShaderMaterial and verified that the assigned texture rendered correctly in-engine.

Issue Encountered:

> While testing my custom fragment() shader, the scene kept running the wrong main scene and showed nothing, but after switching to node_3d.tscn with a Camera3D the textured cube rendered correctly.

Screenshots:

![Godot Machine](https://github.com/user-attachments/assets/71511ed8-8bcd-4669-bef6-6c623b7b16b6)
<img width="1918" height="942" alt="image" src="https://github.com/user-attachments/assets/77280555-7e0e-4bb3-8d3e-9d2b62f1407e" />


