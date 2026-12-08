
---
title: Hardware V2.0
---

# Hardware V2.0

## Overview

Throughout the development of my subsystem for the automated laundry folding device, I encountered several challenges related to PCB design, component footprints, hardware assembly, and testing. If I were to develop a second version of my hardware, I would focus on improving reliability, simplifying assembly, and making the subsystem easier to troubleshoot and integrate.

## Proposed Hardware Improvements

### 1. Component Footprint Verification

The most important improvement would be verifying every component footprint before submitting the PCB for manufacturing. One of the main issues I encountered was the difference in pin orientation between the H-bridge schematic and its PCB footprint.

For Version 2.0, I would compare the footprint dimensions, pin numbering, and orientation directly against the manufacturer's datasheet to ensure compatibility.

### 2. H-Bridge Implementation

Due to the footprint issue, I had to place the H-bridge on a breadboard and use jumper wires to connect it to my PCB.

In a second version, I would correct the H-bridge footprint and ensure that the component could be soldered directly onto the PCB. This would reduce unnecessary wiring, improve connection reliability, and make the subsystem more compact.

### 3. PCB Layout and Component Placement

I would improve the placement of components and connectors to make soldering, testing, and troubleshooting more accessible. I would also include additional test points for important signals, power connections, and motor control outputs.

These improvements would make it easier to identify electrical issues without requiring modifications to the assembled PCB.

### 4. Hardware Testing and Verification

Before manufacturing a second PCB, I would perform additional testing using a breadboard to verify the H-bridge, linear actuator, and microcontroller connections.

I would also order the PCB earlier to allow sufficient time for assembly, troubleshooting, and potential design corrections before subsystem integration.

## Conclusion

Developing the first version of my hardware provided valuable experience in PCB design, manufacturing, and embedded systems. Although several unexpected challenges occurred, they helped me recognize the importance of verifying component footprints and testing hardware throughout the design process.

A second version would prioritize simplicity, reliability, and ease of assembly while maintaining the original functionality of the linear actuator subsystem.
