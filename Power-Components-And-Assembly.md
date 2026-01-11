## Power Components and Assembly

This section is divided into several sub-parts.

### Batteries

#### Parts 
- XT-90 Connector
- 40A Blade Fuse
- Marine/Car Fuse Holder
- 12AWG and 22AWG wires

We are using 14.8V batteries with attached XT-90 female connectors. For each battery, we take a male XT-90 connector, solder 12AWG wires for each terminal, and connect a blade-fuse (40A) in series with the positive terminal wire. Then we route the wires through the MOSFET-circuit for switching. 

### Inter-Enclosure Power
We will use 2 12AWG wire to transfer power to the Eletronics Enclosure (2 separate PDBs). 

We use male-female crimp-terminals to keep the connections modular.


- We are using a MOSFET based circuit for the switching circuit. This connects directly with the battery eliminating the need for a step-down/buck converter. 

### Killswitch
We use the Blue Robotics [Killswitch](https://bluerobotics.com/store/comm-control-power/switch/switch-10-5a-r1/). Since it is not rated for high-current, we are prompted to use a Relay Circuit for switching.


// TO DO

### PDB 

// TO DO 
