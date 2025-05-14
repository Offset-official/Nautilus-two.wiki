
# Design Improvements

During the development and maintenance of the Nautilus One, our team identified several challenges and areas for improvement. This document outlines implemented enhancements and planned improvements for future iterations.

## Electronic and Mechanical Systems

- **Kill Switch**: The Reed Switch circuit proved too fragile. Blue Robotics switches allow controlling circuits inside watertight enclosures without opening them, but Reed switches might be preferable for future iterations as they only require a tap rather than a hard twist.

- **PCBs vs Wiring**: Future iterations should use PCBs instead of loose wires to simplify electronics and improve reliability.

- **Subcon Charging Cable**: Implementing external charging capabilities eliminates the need to open the hull for battery charging.

## Hull Design and Waterproofing

- **Single vs Dual Hull**: Replacing the two-hull design with a single hull would reduce electronic complexity and waterproofing challenges, enabling faster updates and testing.

- **Gasket Maintenance**: Proper lubrication and avoiding over-tightening are crucial for waterproofing. Over-tightening loosened grooves and required helicoils, which proved ineffective.

- **Quality Hardware**: Investing in high-quality tools and fasteners for frequently accessed components (flanges and end caps) is essential, as lower-quality items deteriorate quickly.

## Materials and Buoyancy

- **SLA 3D Printing**: This technology excelled for underwater applications, providing strength and durability without absorbing water, thus maintaining consistent buoyancy.

- **Custom Buoyancy Foams**: The robot can benefit from custom-printed buoyancy foams for maintaining consistent depth control.

## Propulsion System

- **Thruster Configuration**: Three thrusters proved insufficient for complex maneuvers in constrained spaces. A six-vector configuration would maximize mobility for specialized applications.