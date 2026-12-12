
### Aim
To model and assemble a flange coupling in Autodesk Fusion using parametric sketching, revolved/extruded solid features, circular hole patterns, and assembly joints to transmit torque between two co-axial rotating shafts while maintaining alignment.

### Procedure
1. **Set up components and parameters**  
   Create a new design in the Design workspace and create separate components for the two flange halves, shafts, keys, and fasteners. Define key dimensions (shaft diameter, hub outer diameter, flange outer diameter, bolt circle diameter/PCD, bolt count, and keyway size) in **Modify > Change Parameters** for easy updates.
2. **Create a flange cross-section and revolve**  
   Activate the first flange component, start a **Create Sketch** on a plane passing through the shaft axis, and draw the half-section profile (hub, shoulder/fillet, and flange rim) plus a centerline axis. Use **Create > Revolve** around the axis to generate the solid flange body.
3. **Add bore, keyway, and bolt hole pattern**  
   Sketch the shaft bore and keyway slot on the hub face and use **Create > Extrude (Cut)** through the hub. On the flange face, draw a construction circle for the pitch circle diameter (PCD), place one bolt hole, and use **Create > Pattern > Circular Pattern** around the central axis to distribute the holes evenly.
4. **Model or mirror the second flange, shafts, and fasteners**  
   Create the second flange half (mirroring or adjusting hub/spigot or recessed mating features as needed), model the two co-axial shafts with matching keyways, and create or insert standard hex bolts and nuts matching the bolt hole diameter.
5. **Assemble components with joints and inspect**  
   Use **Assemble > Joint (J)** to align the shaft axes, mate the two flange faces flush, align the keyways, and seat the bolts and nuts in the patterned holes. Ground one primary component and run **Inspect > Interference** to verify zero unintended overlap between mating parts.

### Output
<img width="1600" height="900" alt="1e87dd4d-c068-4c37-bd95-8034918a4fe6" src="https://github.com/user-attachments/assets/a756812b-c5c6-43cb-b904-3829a619591e" />




### Result
A complete, parametric 3D CAD model and assembly of the flange coupling was created in Autodesk Fusion, featuring revolved/extruded hub and flange geometry, equally spaced bolt holes via circular pattern, keyway seats, and mated assembly joints ready for engineering drawings or stress simulation.
