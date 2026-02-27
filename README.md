# CMOS Inverter Analysis

## Objective
To study CMOS inverter behavior, transistor sizing effects, and delay characteristics relevant to VLSI Physical Design.


## Why CMOS Inverter is Important

The CMOS inverter is the **fundamental standard cell** used in digital IC design.

All complex logic gates are built from this structure, and its delay directly impacts:
- Cell libraries
- Timing analysis
- Power consumption
- Overall chip performance


## Basic Operation

A CMOS inverter consists of:
- PMOS transistor (pull-up network)
- NMOS transistor (pull-down network)

When:
Input = 0 → PMOS ON, NMOS OFF → Output = VDD  
Input = 1 → PMOS OFF, NMOS ON → Output = GND


## Why PMOS is Made Wider Than NMOS

Electron mobility (NMOS) > Hole mobility (PMOS)

So NMOS is naturally faster.

To balance rise and fall times:
PMOS width is increased to match NMOS drive strength.

Typical sizing ratio:
Wp ≈ 2 to 3 × Wn

This ensures:
- Symmetrical switching
- Balanced propagation delay


## Propagation Delay Concept

Propagation delay depends on:

- Load capacitance (CL)
- Transistor resistance (R)
- Supply voltage (VDD)

Delay approximation:

tp ≈ R × CL

This shows why:
Increasing wire length → increases capacitance → increases delay.


## Effect of Load Capacitance

Higher load capacitance causes:
- Slower output transition
- Increased rise/fall time
- Larger timing delay

This is critical during:
Placement and Routing in Physical Design.


## Relevance to Backend Physical Design

Physical Design engineers must consider:

- Cell sizing impacts timing closure
- Routing parasitics increase CL
- Delay must be controlled for setup timing
- Library characterization depends on inverter behavior

Thus, even simple inverter physics directly affects chip timing.


## Learning Outcome

Through this study I aim to:
- Connect device physics with timing analysis
- Understand delay sources in real silicon
- Build strong foundation for ASIC Physical Design roles
