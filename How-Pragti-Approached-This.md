## Background
The first version of the terrain generator lived entirely inside `main.gd`. It directly configured noise, generated a mesh, and set up the camera and lighting. While functional, this approach made the script too large and less reusable.

## Refactor Goals
* Separate concerns by moving terrain generation logic out of `main.gd`.  
* Make parameters adjustable in the Inspector instead of hardcoding.  
* Improve readability so `_ready()` only handles scene composition.  

## New Structure

### Scripts
* `TerrainGenerator.gd` handles terrain creation. It exposes parameters as `@export` variables, allowing them to be tweaked in the Inspector. It contains the noise setup, mesh construction, and vertex/index generation.  
* `main.gd` is simplified. It only adds terrain, camera, and sunlight. It references the `TerrainGenerator` node and calls its `generate()` function.  

## Outcome
* `_ready()` in `main.gd` is now much cleaner and reads like a scene description.  
* Parameters can be adjusted visually in the Godot editor.  
* `TerrainGenerator.gd` is a reusable, modular component that can be dropped into other projects.  