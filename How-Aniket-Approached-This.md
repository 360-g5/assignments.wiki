# How Aniket Approached This

The terrain looked blocky because each triangle was created with its own vertices, 
so lighting couldn’t blend across them.  

### Fix
- Added `st.index()` so vertices are shared between triangles.
- Used `st.generate_normals()` so normals are averaged for smooth shading.

### Screenshots
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 1 38 55 PM" src="https://github.com/user-attachments/assets/6262ff57-f95a-4918-8185-ed97ef31c8c1" />
<img width="1440" height="900" alt="Screenshot 2025-10-01 at 1 39 14 PM" src="https://github.com/user-attachments/assets/d16be322-37d3-4069-9f07-584dbf83cba6" />
