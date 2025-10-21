## 1. Making a curve
To start, I set a number of test points for the Curve3D of the Path3D node and displayed some debug sphere and line meshes.

<img width="600" src="https://github.com/user-attachments/assets/7d1ae067-7b99-4d20-8cc1-eb259db2b16a" />



## 2. Triangle mayhem
It was time to try to generate meshes from the curve points! Freya Holmer's [Unite 2015 talk](https://www.youtube.com/watch?v=o9RK6O2kOKo) video helped me a lot with how to do it, but even then, I really struggled with wrapping my mind around Godot's coordinate system and so specified my triangle indices in a way that I _thought_ was clockwise, but was in fact not. 

Invisible backwards triangles haunted me for some time.

<img width="500" src="https://github.com/user-attachments/assets/f9e7ed28-48b8-4781-879e-144d4a229766" /> <img width="500" src="https://github.com/user-attachments/assets/6bba8104-ebaa-430f-8054-7895d9bbbee0" /> 

Above on the left, you can see the few triangle meshes that faced the correct direction, and then on the right, with culling disabled so all the triangles are visible.

After narrowing down what the problem was, I finally got the triangles all facing the same way! The track wasn't much to look at, but it was visible.

<img width="600" src="https://github.com/user-attachments/assets/3db88d91-fa17-4bc7-9d6b-afb9613dc20f" />

## 3. Adding splines
By adapting the code provided in Week 4 for the Splines example project, I was able to makes splines from the control points during the track mesh generation process. 

<img width="500" src="https://github.com/user-attachments/assets/4d7686e5-2db5-4529-b476-db18c9b86a35" /> <img width="500" src="https://github.com/user-attachments/assets/9725a404-17c7-4b54-9859-f081286540b4" />

Since the example project spline is not a closed loop, trying to use it without a way to connect the two ends led to some unexpected overlapping (above left), so I added a way to wrap up the loop (above right).

After turning off the debug meshes and changing the mesh colour, the track was really coming together.

<img width="500" src="https://github.com/user-attachments/assets/6b3e4d9b-f786-47da-9f49-6f369e09d4d1" /> <img width="500" src="https://github.com/user-attachments/assets/d019898f-631e-49e4-8fc2-e74b1fdd97ef" />

## 4. Integrating Hilbert curve as part of layout
After Aniket implemented the Hilbert space-filling curve in the project, we had all the tools we needed to move on from our little testing loops and start laying out the actual track. 

<img width="500" src="https://github.com/user-attachments/assets/c7e6f739-3c7f-461f-b201-bd0c1b2d8ae1" />
<img width="500" src="https://github.com/user-attachments/assets/85bcdd10-1ed1-48ad-abd0-8d9dcd2f229d" />

After a few adjustments to the function that fits the Hilbert curve between two points on the base loop, I was able to shift, scale, and rotate the Hilbert curve easily. After some fine-tuning of the base control point positions, it was done.


<img width="600" src="https://github.com/user-attachments/assets/3b478544-fc42-432f-ae3f-b5f0b70b6c91" />
