### Aim
To model and assemble a spigot and cotter joint (a mechanical fastening used to rigidly connect two coaxial rods transmitting axial tensile or compressive loads) in Autodesk Fusion, using parametric sketches, extrusions, slots, and assembly joints.

### Procedure
1. **Set up units and a component-based file**  
   Start a new design in Autodesk Fusion and verify your document units (typically mm) under **Browser > Document Settings > Units**. Create three separate **New Components** right away—`Spigot`, `Socket`, and `Cotter`—so each part stays organized with its own timeline and joints.
2. **Model the Spigot component**  
   Activate the `Spigot` component. Create a sketch on a principal plane (such as the XZ or XY plane) showing the main rod profile and the reduced spigot end, then use **Revolve** (or **Extrude**) around the centerline axis. Create a new sketch on a plane perpendicular to the slot direction, draw the rectangular slot profile at the required axial position, and use **Extrude (Cut)** through the spigot end. Add small **Fillet** features on sharp internal corners where appropriate.

### Output
<img width="1600" height="900" alt="d8720eaa-c894-45a5-b231-8d42c59bb5c4" src="https://github.com/user-attachments/assets/d0eff4d7-5f89-4256-b93b-27cf6e2e1150" />


### Result
A 3D parametric CAD model and complete assembly of the spigot and cotter joint is created in Autodesk Fusion, with individual Spigot, Socket, and Cotter components properly aligned, mated, and verified free of unintended interference.

---
