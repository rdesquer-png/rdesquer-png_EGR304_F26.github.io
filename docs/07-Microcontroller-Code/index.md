
---
title: Microcontroller
---

# Microcontroller

## Overview

The PIC18F57Q43 microcontroller controls the linear actuator subsystem of the automated laundry folding device. The microcontroller sends digital signals to the H-bridge to control the extension and retraction of the actuator.

## Pin Configuration

| Pin | Direction | Function |
|---|---|---|
| RF0 | Output | Actuator extension |
| RF1 | Output | Actuator retraction |

## H-Bridge Control

| RF0 | RF1 | Actuator Operation |
|---|---|---|
| 0 | 0 | Stop |
| 1 | 0 | Extend |
| 0 | 1 | Retract |

## Microcontroller Code

The following proposed code was developed for MPLAB X using the XC8 compiler and MCC configuration.

```c
#include "mcc_generated_files/system/system.h"

#define _XTAL_FREQ 4000000UL

// Linear actuator control pins
#define EXTEND  LATFbits.LATF0
#define RETRACT LATFbits.LATF1

// Stop the linear actuator
void Actuator_Stop(void)
{
    EXTEND = 0;
    RETRACT = 0;
}

// Extend the linear actuator
void Actuator_Extend(void)
{
    Actuator_Stop();
    __delay_ms(100);

    EXTEND = 1;
    RETRACT = 0;
}

// Retract the linear actuator
void Actuator_Retract(void)
{
    Actuator_Stop();
    __delay_ms(100);

    EXTEND = 0;
    RETRACT = 1;
}

int main(void)
{
    SYSTEM_Initialize();

    // Configure RF0 and RF1 as digital outputs
    ANSELFbits.ANSELF0 = 0;
    ANSELFbits.ANSELF1 = 0;

    Actuator_Stop();

    TRISFbits.TRISF0 = 0;
    TRISFbits.TRISF1 = 0;

    while (1)
    {
        // Extend actuator
        Actuator_Extend();
        __delay_ms(3000);

        // Stop actuator
        Actuator_Stop();
        __delay_ms(1000);

        // Retract actuator
        Actuator_Retract();
        __delay_ms(3000);

        // Stop actuator
        Actuator_Stop();
        __delay_ms(1000);
    }

    return 0;
}
```

## Code Explanation

The program initializes the microcontroller and configures RF0 and RF1 as digital outputs. Three separate functions control the extension, retraction, and stopping of the linear actuator.

A short delay is implemented before changing the actuator's direction to prevent immediate switching between operating states.

## Expected Operation

The demonstration program follows the sequence below:

1. Extend the linear actuator for three seconds.
2. Stop the actuator for one second.
3. Retract the linear actuator for three seconds.
4. Stop the actuator for one second.
5. Repeat the sequence.

This sequence is intended to demonstrate the folding and resetting motion of the actuator subsystem.

## System Integration

The actuator subsystem is responsible for controlling the longer folding panel of the automated laundry folding device. The extension and retraction functions provide the foundation for integrating actuator control into the team's overall folding sequence.
