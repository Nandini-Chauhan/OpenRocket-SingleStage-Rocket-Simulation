# OpenRocket Single-Stage Rocket Design & Simulation
### India Space Lab — Winter Internship Training Program | March 2026

## Overview
Designed, simulated, and optimized a single-stage model rocket using OpenRocket
as part of the India Space Lab Winter Internship Program. The project covers
full subsystem design, aerodynamic stability analysis, motor selection,
and flight simulation verification.

## Mission Results

| Parameter        | Target      | Achieved       | Status  |
|------------------|-------------|----------------|---------|
| Apogee           | ≥ 1,000 m   | 1,063 m        | ✅ PASS |
| Stability Margin | 1.0–2.0 cal | 1.53 cal       | ✅ PASS |
| Max Mach Number  | < 0.8       | Mach 0.664     | ✅ PASS |
| Lift-off Mass    | ≤ 1,500 g   | 943 g          | ✅ PASS |
| Thrust-to-Weight | > 5:1       | ~13.5:1        | ✅ PASS |

## Rocket Design Summary
- Nose Cone: Ogive (tangent ogive profile) — selected for lowest drag in subsonic flight
- Body Tube: 950 mm length, 76.2 mm diameter (BT-80 standard airframe)
- Fins: 4-fin trapezoidal set — optimized for stability margin and roll control
- Motor: AeroTech H125W-6 (H-class certified, avg thrust ~125 N)
- Recovery: Single-deployment parachute with shock cord
- Avionics: Altimeter + 75g payload mass (forward-loaded for CG optimization)

## Stability Analysis
- CG Position: 24.203 in from nose
- CP Position: 28.798 in from nose
- Stability Margin: 1.53 calibers (12.3%) at M = 0.300

## Tools & Skills
OpenRocket · Aerospace Simulation · Aerodynamic Stability Analysis ·
Flight Trajectory Modelling · Motor Selection · Physics-Based Design ·
Space Technology · Scientific Computing

## Files in This Repository
- NandiniChauhan.ork — OpenRocket design file
- India_SpaceLab_Report_NandiniChauhan.pdf — Full design & simulation report
- India_SpaceLab_Assignment_Brief.pdf — Original mission requirements

## About
Project completed as part of the India Space Lab Winter Internship Training
Program (February–March 2026).
Student: Nandini Chauhan | MIET | Roll No: 2400681530055
