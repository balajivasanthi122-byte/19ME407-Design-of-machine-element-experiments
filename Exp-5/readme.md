
### Aim
To model and assemble a plumber block (comprising the base, cap, split bearing/bush, and fasteners) in Autodesk Fusion using parametric sketches, solid extrusions/revolves, fillets/chamfers, assembly components, and joints.

### Procedure
1. **Set up units and components**  
   Open a new design in Autodesk Fusion, set **Document Settings → Units** to mm, save the file, and create distinct **New Components** for `Base`, `Cap`, `Bearing_Bush` (top and bottom halves), and `Fasteners`.
2. **Model the plumber block base**  
   Activate the `Base` component and sketch its side profile on a vertical plane (foot plate, web/ribs, and semicircular saddle seat for the bearing/bush). Use **Extrude** symmetrically and add **Hole** features for the foundation mounting slots/holes and cap bolt holes, plus **Fillet** and **Chamfer** on stress-concentrating corners.
3. **Model the cap and split bearing bush**  
   Activate `Cap`, project the mating split line and bolt hole centers from `Base`, extrude the cap profile to match the upper bore seat, and add bolt clearance holes and chamfers. Next, activate `Bearing_Bush` (or create `Bush_Lower` and `Bush_Upper` components), sketch the inner shaft bore diameter, outer housing seat diameter, and locating/oil grooves, and **Revolve** or **Extrude** each half.
4. **Model or insert bolts and nuts**  
   Create or insert standard hex bolts/studs and nuts for the cap-to-base joint (and foundation bolts if included in your lab scope) matched to the hole diameters on the `Base` and `Cap`.
5. **Assemble parts with joints and inspect clearances**  
   Switch to the top-level assembly and apply **As-Built Joint** or **Joint** constraints (Rigid for mated housing halves, bush-to-seat fits, and fasteners; Revolute if modeling a shaft). Run **Inspect → Interference** to verify clearances.

### Output
<img width="720" height="315" alt="d4056b22-32f4-485b-b696-89bdb1423407" src="https://github.com/user-attachments/assets/d5082102-6976-47d8-a449-45c751068ce0" />


### Result
A complete, parametric 3D CAD assembly of the plumber block (base, cap, split bearing/bush, and fasteners) was successfully modeled, constrained, and checked for interference in Autodesk Fusion, ready for 2D orthographic/sectional drawing generation or mechanical analysis.
