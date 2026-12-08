
---
title: Power Budget
---

# Power Budget

## Overview

The power budget for the automated garment-folding device estimates the electrical requirements of the subsystem, including the PIC18F57Q43 Curiosity Nano, H-bridge motor driver, linear actuator, and supporting circuitry. The system operates from a 12V DC supply, with an L7805 voltage regulator providing 5V for low-voltage components.

## Power Budget Analysis

The table below summarizes the estimated voltage, current consumption, and power requirements of the subsystem.

![Power Budget](budgetPg1.png){style="width:100%; max-width:900px;"}

The estimated electrical loads include:

- **Microcontroller:** 5V, 50mA
- **Status LED:** 5V, 10mA
- **H-Bridge Logic:** 5V, 20mA
- **Linear Actuator:** 12V, 1A

The estimated total input current is 1.08A, corresponding to approximately 12.96W at 12V DC. These values are preliminary and require verification against actual component specifications.

## Conclusions

The preliminary power budget establishes the expected electrical requirements of the automated garment-folding subsystem. The 12V supply supports actuator operation, while the regulated 5V rail powers the control circuitry. Final verification of actuator startup and stall current, fuse protection, and voltage regulator thermal performance is required before hardware implementation.

## Resources

- [PIC18F57Q43 Microcontroller](https://www.microchip.com/en-us/product/PIC18F57Q43)
- [L7805 Voltage Regulator Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf)
