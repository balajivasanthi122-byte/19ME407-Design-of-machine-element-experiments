### Aim
To model and assemble a plumber block (also known as a pillow block bearing housing) in Autodesk Fusion, establishing proper 2D sketch constraints, solid 3D features (extrude, revolve, fillet, hole/thread), component organization, and assembly joints so the rotating shaft support is accurately represented.

### Procedure
1. **Set up units and components**  
   Open a new design in Autodesk Fusion, verify your document units (typically mm for metric machine drawing exercises), and save the file. Create individual components for the `Base`, `Cap`, `Bearing Bush/Insert`, and `Bolts/Nuts` so each part has its own origin and feature timeline.
2. **Sketch and extrude the base plate**  
   Activate the `Base` component and create a 2D sketch on the horizontal (XZ) or front (XY) plane. Draw the rectangular base footprint, define overall length, width, and thickness with **Sketch Dimension**, and use **Extrude** to form the solid base. Add elongated slots or mounting holes on the left and right ends for foundation bolts.
3. **Build the lower saddle and bearing seat**  
   On the `Base` component, sketch the lower semicircular seat and side ribs/bosses concentric with the shaft centerline axis. Extrude the saddle and ribs symmetrically, then cut the cylindrical bore seat using **Extrude (Cut)** or **Revolve (Cut)** to match the outer diameter of the bearing bush or insert.
4. **Model the upper cap and clamping bosses**  
   Activate the `Cap` component and sketch the upper arch profile matching the split line of the lower saddle. Extrude the cap body symmetrically, add vertical clamping bosses on either side of the bore, and create through-holes or tapped holes aligned with the lower bosses.

### Output
<img width="720" height="367" alt="c6067d86-69b3-4e2b-8b43-98572b07559b" src="https://github.com/user-attachments/assets/c48b5a74-92a2-46ac-816b-845b462f1083" />


### Result
The 3D solid model and assembly of the plumber block were successfully created in Autodesk Fusion with properly constrained sketches, distinct sub-components, machined bores and mounting holes, and interference-free alignment ready for engineering documentation or downstream simulation.
