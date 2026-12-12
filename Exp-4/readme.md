
### Aim
To model and assemble a knuckle joint in Autodesk Fusion—a mechanical pin joint used to connect two collinear rods subjected to axial tensile or compressive forces while permitting slight angular alignment or easy disassembly.

### Procedure
1. **Set up the assembly file and units**  
   Open Autodesk Fusion, save a new design named `Knuckle_Joint_Assembly`, and verify your active document units (typically mm) under **Document Settings > Units**. Create four empty top-level components: `Single_Eye`, `Fork_End`, `Knuckle_Pin`, and `Collar`.
2. **Model the Single Eye**  
   Activate `Single_Eye` and sketch a circle on a vertical plane for the cylindrical eye boss, extruded symmetrically along the rod axis. Add a coaxial through-hole for the knuckle pin, then sketch and extrude the connecting rod shaft on one side with fillets on sharp transitions.
3. **Model the Fork End**  
   Activate `Fork_End` and sketch a U-shaped yoke (two parallel jaws/prongs) spaced wide enough to clear the `Single_Eye` thickness with a small running clearance. Extrude the fork profile symmetrically, drill coaxial pin holes through both prongs, and model the mating rod shaft on the opposite side.
4. **Model the Knuckle Pin and Collar**  
   Activate `Knuckle_Pin` and revolve or extrude a stepped cylindrical pin sized to fit the aligned eye and fork bores, including a head on one end and a cross-hole near the tip for a split/taper pin or a groove for a collar. Activate `Collar` and model a matching retaining ring or pin if your design uses one.

### Output
<img width="1600" height="900" alt="fbf6429b-3f3d-42ef-846c-23637d7d4c07" src="https://github.com/user-attachments/assets/13f006d9-69c0-49f7-8179-25692a9f48b6" />


### Result
The 3D knuckle joint assembly was successfully modeled, constrained, and verified in Autodesk Fusion, with the single eye, fork end, knuckle pin, and retaining hardware properly aligned, free of unintended interferences, and ready for engineering drawings or simulation.
