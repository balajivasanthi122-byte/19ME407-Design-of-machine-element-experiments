
### Aim
To model, assemble, and verify the motion of a bench vise (often spelled bench vice) in Autodesk Fusion using a bottom-up or top-down parametric component workflow, creating a complete multi-part mechanical assembly ready for interference checking, motion study, and 2D engineering drawings.

### Procedure
1. **Set up units and parameters**  
   Open a new design in Autodesk Fusion, set your document units (typically mm for metric mechanical projects), and create User Parameters in **Modify > Change Parameters** for key dimensions such as jaw width (`jaw_width`), maximum opening (`max_opening`), lead screw diameter (`screw_dia`), and base bolt circle diameter.
2. **Create top-level component structure**  
   In the Browser, create separate **New Components** for each part (`Fixed_Body`, `Swivel_Base`, `Movable_Jaw`, `Jaw_Plate_Fixed`, `Jaw_Plate_Movable`, `Lead_Screw`, `Handle_Bar`, `End_Cap`, and fasteners). Keeping each part in its own component prevents accidental body merging and makes joints and drawings much cleaner.
3. **Model the fixed body and base**  
   Activate `Fixed_Body` and sketch the side profile on a vertical plane, then **Extrude** symmetrically to set the jaw width. Add the guide slot/channel, mounting holes, and bosses using **Extrude**, **Fillet**, and **Hole**. If using a swivel base, model `Swivel_Base` separately with matching mounting/locking slots.
4. **Model the movable jaw and jaw plates**  
   Activate `Movable_Jaw`, project key reference geometry from `Fixed_Body` (such as the slideway width and screw axis) so dimensions stay linked, and extrude the sliding block and front jaw face. Model `Jaw_Plate_Fixed` and `Jaw_Plate_Movable` with countersunk screw holes and gripping ridges/grooves, then create threaded holes with the **Thread** tool.

### Output
<img width="1600" height="900" alt="16e01f53-3396-4d40-82ee-2a3e5c020b07" src="https://github.com/user-attachments/assets/03b49435-1635-4812-8188-3d6fd66fcedb" />


### Result
A fully constrained, parametric 3D CAD assembly of a bench vise was successfully created in Autodesk Fusion, with distinct components, realistic mechanical joints (sliding jaw travel and screw/handle rotation), verified interference-free clearances, assigned material properties, and readiness for 2D manufacturing drawings or stress/motion analysis.
