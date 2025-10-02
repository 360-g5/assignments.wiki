# Terrain Generation Progress

## Initial Approach
When I first started, I wrote my terrain generator using scripts similar to **Aniket’s** and **William’s** examples. However, I wasn’t satisfied with my approach, since I felt like I was relying too heavily on scripting, and the results didn’t look very natural. While exploring tutorials on YouTube about creating terrain in Godot, I realized I could recreate the same effect in a much simpler way.

---

## Shader-Based Terrain
I began by creating a **PlaneMesh** in my scene and increasing its subdivisions so it had enough vertices to be displaced. After that, I created a **ShaderMaterial** and wrote a simple `vertex()` shader that samples values from a **heightmap texture** and pushes the vertices up or down depending on the brightness of each pixel.

- At first, I experimented with **Cellular noise** for the heightmap. However, the results looked too sharp and spiky, resembling cliffs rather than dunes.  
- I then switched to **Perlin noise** after seeing Aniket’s and William’s code. This produced much smoother gradients, giving me rolling hills that felt more like real desert sand.

---

## Using NoiseTexture2D
To make this work, I recreated **Sho and Fahim’s 2D texture** using **FastNoiseLite**, then passed it into the shader as a **NoiseTexture2D**.

Inside the shader’s `vertex()` function:  
- I sampled the **UV coordinates** of the plane.  

This setup allowed me to easily tweak **frequency, octaves, gain, etc** in the noise resource until I found a balance that created natural-looking sandy hills.

![PlaneMesh with ShaderMaterial](https://github.com/user-attachments/assets/b05f44f1-bbe8-42df-8dbc-3b7743d983a9)

---

## Refinements: Lighting & Camera
Finally, I refined the appearance with lighting and camera adjustments:  
- Added a **DirectionalLight3D**.    
- Adjusted **energy** and **color** and **shadows** and etc to resemble warm desert sunlight.  

Sho also improved my code (and Aniket’s code), helping refine the setup into this **perfectly looking sand dune scene**.

![Final sand dune rendering](https://github.com/user-attachments/assets/fc4f9a88-dd98-492c-8c0d-09321ef9bf92)


