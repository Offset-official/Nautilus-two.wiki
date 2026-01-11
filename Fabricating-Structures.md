This page details the creation of the various parts in Nautilus.

## 3D Printed Parts

All part designs were created using SolidWorks, which is preferred for its parametric modeling capabilities, comprehensive simulation tools, and excellent assembly management that allows for precise fit testing before manufacturing.

We used:
- Formlabs Form 3 SLA printer (expensive)
- Bambu Labs Carbon X1 with 100% infill 

Our 3D printed components include:
- **Kill Switch**: Emergency cutoff mechanism for quickly disabling the AUV
- **Resin filled underwater Connector**: Waterproof electrical connection housing
- **Spacer for clamps**: Component ensuring correct spacing between clamped elements 
- **Battery holders**: Component ensuring battery is held firmly inside the enclosures
- **Vectored Thruster Mount**: Component made from SLA so that it can strong and non porous.
- **Camera mounts**: Component made from SLA to hold the camera in place. 
## Laser Cut Parts

We export DXF files directly from SolidWorks sketches for our laser cutting needs. Our laser cut components include:

- **ACP Weight plates**: 8mm thickness, providing ballast and structural support
- **Acrylic Electronics plate**: 5mm thickness, serving as the mounting surface for electronic components
- **Acrylic Eletronics plate holder**: 8mm thickness, for mounting the electronics tray. 
- **ACP Chassis**: 3mm thickness, for holding the enclosures and mount the thrusters. 

## Printing Stickers

To ensure proper handling during transportation and assembly, we created several types of stickers:

- **Fragile stickers**: Applied to the AUV transport case to alert handlers about delicate contents
- **Orientation stickers**: Used to mark correct clamp positions and AUV orientation for assembly
- **Branding stickers**: Offset printed for team identity



## General Tips
### Small Holes and Threading

3D printers struggle with small holes due to limited resolution and material behavior. Holes typically print undersized, requiring post-processing for proper fit.

For simple bolt-through applications, printed holes work adequately when drilled to final size. However, for threaded connections that require repeated assembly/disassembly, printed threads wear out quickly and fail prematurely.

For reliable threaded connections, we use heat set inserts. These metal threaded bushings:
- Provide strong metal threads in plastic parts
- Allow multiple assembly/disassembly cycles without degradation
- Distribute load better than plastic threads

#### Installing Heat Set Inserts:
1. Design holes 0.1-0.2mm larger than insert diameter
2. Heat soldering iron to 170-215°C 
3. Place insert on hole (knurled edge down)
4. Apply gentle pressure with iron until flush
5. Allow 10-15 seconds cooling time

Ensure at least 1-2mm wall thickness around inserts for structural integrity.

### Print Orientation

Part orientation impacts strength and support requirements:
- Align print layers parallel to applied forces
- Choose orientations minimizing support structures for easier post-processing
