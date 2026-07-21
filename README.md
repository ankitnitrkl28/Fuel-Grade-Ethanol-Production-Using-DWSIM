[README.md](https://github.com/user-attachments/files/30239659/README.md)
# Design and Optimization of an Industrial Ethanol Distillation System Using DWSIM

## Project Overview

This repository contains a rigorous chemical process simulation model built in **DWSIM v6.0+**. The flowsheet models a commercial continuous ethanol distillation facility utilizing atmospheric tray distillation, total condensation, reflux recycling, and kettle reboiler operation for the separation of ethanol from a dilute fermentation broth.

The simulation is based entirely on core Chemical Engineering principles including **Mass Transfer Operations (MTO)**, **Heat Transfer Operations (HTO)**, and **Fluid Mechanics**, demonstrating the industrial design and optimization of an ethanol-water separation process.

---

## Process Flow Architecture

The plant is engineered across five primary operational sections.

### Feed Preparation

A dilute ethanol-water fermentation broth is pumped from storage and preheated close to its bubble-point temperature before entering the distillation column. Feed preheating minimizes reboiler duty while improving vapor-liquid equilibrium conditions inside the column.

### Atmospheric Distillation

The preheated feed enters a tray distillation column operating under atmospheric pressure. Separation is achieved through vapor-liquid equilibrium where ethanol, being the more volatile component, preferentially rises through the column while water concentrates toward the bottom. Column performance is optimized through reflux ratio, feed stage location, operating pressure, and feed thermal condition.

### Condensation & Reflux System

The ethanol-rich overhead vapor enters a total condenser where it is completely condensed into liquid. A controlled portion of the condensed liquid is returned to the column as reflux while the remaining liquid is withdrawn as the distillate product. Internal reflux enhances tray-to-tray mass transfer and improves product purity.

### Reboiler Operation

A kettle reboiler continuously supplies latent heat to the bottom of the column, generating vapor that rises through the trays and provides the driving force required for continuous ethanol-water separation.

### Bottoms Recovery

The water-rich bottoms stream is continuously withdrawn from the base of the column. The low ethanol concentration in this stream demonstrates efficient recovery of ethanol from the original fermentation broth.

---

## Separation Principle

### Vapor-Liquid Equilibrium

The separation process is governed entirely by vapor-liquid equilibrium. Ethanol possesses a lower boiling point than water and therefore preferentially transfers into the vapor phase while water remains concentrated in the liquid phase.

### Ethanol-Water Azeotrope

The ethanol-water mixture forms a minimum-boiling azeotrope at approximately **95.6 wt% ethanol** under atmospheric pressure. Conventional distillation alone cannot produce fuel-grade ethanol (99.5 wt%) regardless of reflux ratio or tray count. This simulation therefore models the primary distillation section of an industrial ethanol production facility while discussing downstream dehydration technologies required to achieve fuel-grade ethanol.

---

## Thermodynamics & Engineering Specifications

**Fluid Package:** NRTL (Non-Random Two Liquid) Activity Coefficient Model (selected for accurate prediction of highly non-ideal ethanol-water vapor-liquid equilibrium).

**Operating Pressure:** Atmospheric Pressure (1.01325 bar).

**Feed Conditions:** 1000 kg/h fermentation broth containing 12 wt% ethanol and 88 wt% water.

**Product Specification:** Approximately 92 wt% ethanol distillate with less than 0.5 wt% ethanol remaining in the bottoms stream.

**Simulation Platform:** DWSIM v6.0+

**Major Unit Operations:** Feed Pump, Feed Heater, Distillation Column, Total Condenser, Reboiler, Material Streams, Energy Streams.

---

## Engineering Analysis

The simulation investigates the influence of important operating parameters on column performance.

- Reflux Ratio Optimization
- Feed Stage Optimization
- Feed Temperature Analysis
- Operating Pressure Analysis
- Material Balance
- Component Balance
- Energy Balance
- Condenser Duty Estimation
- Reboiler Duty Estimation
- Pump Design
- Pipe Sizing
- Reynolds Number Calculation
- Column Diameter Estimation

---

## Future Process Optimizations

To upgrade this simulation into a complete industrial fuel-ethanol production facility, the following downstream processes can be implemented.

### Molecular Sieve Dehydration

Integrating a molecular sieve adsorption unit downstream of the distillation column to increase ethanol purity from approximately 92 wt% to **99.5 wt% fuel-grade ethanol**.

### Pressure Swing Distillation

Operating multiple distillation columns at different pressures to exploit changes in azeotropic composition and improve ethanol recovery.

### Heat Integration

Recovering thermal energy from the hot bottoms stream to preheat the incoming fermentation broth, significantly reducing steam consumption in the reboiler.

### Extractive Distillation

Replacing conventional distillation with extractive distillation using an appropriate entrainer to overcome the ethanol-water azeotrope and achieve higher ethanol purity.

### Rigorous Tray Hydraulics

Extending the equilibrium-stage simulation to include tray efficiency, hydraulic pressure drop, flooding analysis, weeping analysis, and detailed tray design calculations.

---

## About

Industrial Ethanol Distillation System via Atmospheric Distillation Using DWSIM

---

## Resources

Readme

Activity

---

## License

This project is released under the MIT License.
