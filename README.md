# CD4001B – CMOS ASIC Design (TSMC 180 nm)

## Overview
Design and verification of a CD4001B integrated circuit (quad 2-input NOR gate) implemented in CMOS TSMC 180 nm technology (1P6M, 1.8 V).

Project included schematic design, buffer optimization, layout implementation, ESD protection and pre/post-layout verification.

## Specifications
- Technology: TSMC 180 nm CMOS (1P6M)
- Supply voltage: 1.8 V ±10%
- Operating temperature: −30 °C to +125 °C
- Output current: IO > 15 mA DC
- Minimum frequency: 30 MHz @ CL = 25 pF
- ESD protection implemented
- PAD layout compliant (60µm × 70µm)

## What Was Designed
- 2-input NOR gate (CMOS topology)
- 4-stage output buffer
- Complete netlist
- Full custom layout
- ESD protection structure
- PAD structure

## Verification

### 1. Logical Function Verification
- Pre-layout simulation
- Post-layout simulation
- Matching logic behavior confirmed

### 2. Output Current Capability
- IO− and IO+ tests using DC analysis
- Corner analysis for:
  - VDD = 1.62 / 1.8 / 1.98 V
  - T = −30 / 25 / 125 °C
- Comparison between pre- and post-layout models

### 3. Frequency Analysis
- Transient simulation (.tran)
- 30 MHz input signal
- CL = 25 pF load
- Verified dynamic behavior

### 4. Application Buffer Test
- CL = 25 pF
- RL = 2 kΩ
- Verified correct logic levels under realistic load

## Layout
- Single NOR2 cell layout
- Full chip top-level layout
- ESD protection structures
