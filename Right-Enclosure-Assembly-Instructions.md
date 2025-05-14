# Right Enclosure (ML Inference) Assembly Instructions

This guide details the assembly process for the internals of the right enclosure, which serves as the ML inference center for the AUV. The right enclosure contains critical components including the Jetson Nano, LED lighting system, power management systems, and thruster connections.

## Components Required
- Jetson Nano
- LED
- Power Distribution Board (PDB)
- 14.8V Battery
- Battery holder
- Volt meter
- 2-inch LCD diagnostic screen
- Screen mounting bracket
- Electronics tray
- Two thruster connections
- Assorted screws and mounting hardware
- Silicon grease
- Gaskets
- Tie rods
- Flanges
- Clear acrylic end cap
- Aluminum end cap with holes (opposite side)
- Blank penetrators for unused holes
- O-rings for flanges and end caps

## Assembly Steps

### 1. Install Battery Mount
Attach the 14.8V battery holder to the electronics tray board using appropriate screws. Test fit the battery to ensure proper alignment and clearance before proceeding.

### 2. Mount Power Distribution Board
Secure the PDB to the electronics tray. Before mounting, ensure all necessary power leads are pre-soldered. Consider using connectors like XT60s for easier maintenance. Take care not to overtighten screws.

### 3. Install Jetson Nano
Mount the Jetson Nano to the electronics tray using appropriate screws. Route power supply cables underneath for a cleaner installation.

### 4. Install the Volt Meter
Install the volt meter in an accessible location to monitor the 14.8V battery level.

### 5. Install 2-inch LCD Diagnostic Screen
1. Attach the screen mounting bracket to the electronics tray in a position visible through the clear end cap
2. Mount the 2-inch LCD screen to the bracket using the provided screws
3. Connect the screen to the Jetson Nano using appropriate cables (HDMI/USB)
4. Route cables neatly along the electronics tray, securing with cable ties
5. Ensure the screen is positioned to be clearly visible through the acrylic end cap

### 6. Install LED Lighting System
Attach the LED lighting system to the tie rods using tape. Ensure the LEDs are oriented correctly toward the clear acrylic end cap. Connect the LED system to the power source and route cables neatly along the electronics tray.

### 7. Connect Thruster Controls
Connect the two thruster control lines:
1. Connect the first thruster to the designated output
2. Connect the second thruster to the designated output

### 8. Wire Power Management System
Connect the power distribution system from the 14.8V battery to the PDB.

### 9. Install End Cap
Attach the end cap to the enclosure using penetrator nuts. Ensure all cables are connected before securing the end cap, as post-installation connections are difficult. Make sure all endcap holes are filled either by cables or blank penetrators to maintain waterproof integrity.

### 10. Final Enclosure Assembly
After assembling all components on the electronics tray:
1. Clean the edges of the enclosure tubes thoroughly
2. Clean the gaskets and O-rings to ensure they are free of debris
3. Apply silicon grease on the gaskets and O-rings evenly
4. Place the gaskets on the edges of the enclosure tubes
5. Carefully install O-rings on the flanges and end caps
6. Attach the flanges with one side tie rods already connected
7. Insert the electronics tray into the enclosure
8. Tighten the tie rods from the opposite side in a star pattern to ensure equal force distribution
9. Install the clear acrylic end cap, ensuring the O-ring is properly seated and looks flat on all sides
10. Install the aluminum end cap with holes on the opposite side, confirming proper O-ring placement
11. Tighten all end cap screws in a star pattern until the O-ring appears flat around the entire circumference - do not overtighten

## Final Check
Before sealing the enclosure:
1. Verify all components are securely mounted
2. Check all electrical connections
3. Confirm the volt meter is displaying battery levels correctly
4. Ensure the Jetson Nano is properly connected
5. Verify the LCD diagnostic screen is functioning and visible through the end cap
6. Verify the LED lighting system is properly attached to tie rods and oriented correctly
7. Verify all endcap holes are properly sealed with either cables or blank penetrators
8. Check that all O-rings are properly seated and appear flat around their entire circumference

After completing this assembly, your right ML inference enclosure is ready to be integrated with the rest of the AUV system.
