# Blinky-PCB

A 10 LED running light circuit built around a 555 timer and a CD4017 decade counter. The sequence speed is adjustable.

## PCB

<img width="719" height="819" alt="Screenshot_2026-12-21_02-19-20" src="https://github.com/user-attachments/assets/4449011d-7596-4c0d-9327-ef50463a049c" />

## Schematic

<img width="950" height="819" alt="Screenshot_2026-12-21_02-20-01" src="https://github.com/user-attachments/assets/6929ef75-c26f-46af-abf5-0992abb105bb" />

## 3D View

<img width="865" height="913" alt="Screenshot_2026-12-21_02-18-02" src="https://github.com/user-attachments/assets/1ea17393-d77c-40e9-9409-b68c25bcd567" />
<img width="872" height="920" alt="Screenshot_2026-12-21_02-18-28" src="https://github.com/user-attachments/assets/4a657d82-0fa2-4720-9bcd-965e35a410a0" />


## How it works

The NE555P is wired as an astable oscillator and generates a continuous clock signal. RV1, the 50K potentiometer, adjusts the timing and changes how quickly the LEDs sequence.

The clock feeds the CD4017. Each clock pulse advances its active output to the next pin, switching the LEDs in order. After the tenth output, the counter starts the sequence again.

The resistors limit LED current, the capacitors form part of the timing circuit, and J1 provides the power connection. The circuit runs on hardware alone; it has no firmware or microcontroller.

## Tech stack

- **KiCad** schematic, PCB and gerbers + drill
- **NE555P** clock generation
- **CD4017** 10 output decade counter
- **THT components** LEDs, resistors, capacitors, potentiometer and connector

## BOM

| Reference | Component | Value / specification | Qty | Unit price | Line total | Price source |
|---|---|---|---:|---:|---:|---|
| D1–D10 | Through-hole LED | 5mm green LED | 10 | ₹1.09 | ₹10.90 | [Robu](https://robu.in/product-category/through-hole-led/) |
| U1 | Timer IC | NE555P, DIP-8 | 1 | ₹13.00 | ₹13.00 | [Robu](https://robu.in/product-category/clock-and-timer-ic/) |
| U2 | Decade counter IC | CD4017, DIP-16 | 1 | ₹15.00 | ₹15.00 | [Robu](https://robu.in/product/1-month-warranty-841/) |
| C1 | Ceramic capacitor | 10nF (0.01µF), through-hole | 1 | ₹1.18 | ₹1.18 | [Rajiv Electronics](https://rajivelectronics.com/product/0-01-f-10nf-103-63v-ceramic-disc-capacitor-keltron) |
| C2 | Electrolytic capacitor | 1µF, through-hole | 1 | ₹1.60 | ₹1.60 | [Robu](https://robu.in/product-category/aluminium-electrolytic-capacitors/) |
| R1 | Resistor | 1kΩ, axial | 1 | ₹2.46 | ₹2.46 | [Sharvi Electronics](https://sharvielectronics.com/) |
| R2 | Resistor | 470Ω, axial | 1 | ₹0.96 | ₹0.96 | [Robu](https://robu.in/product/470-ohm-0-5w-metal-film-resistor-pack-of-50/) |
| RV1 | Potentiometer | 50kΩ, through-hole | 1 | ₹18.00 | ₹18.00 | [Robu](https://robu.in/product/50k-0-5w-10-1-turn-trimpot-trimming-potentiometer-through-hole-pack-of-2/) |
| J1 | 2-pin connector | 2.54mm male header | 1 | ₹1.16 | ₹1.16 | [Sharvi Electronics](https://sharvielectronics.com/product-category/component/components/connectors/berg_strip/) |
| — | PCB fabrication | Fabrication allowance | 1 | US$10.00 | US$10.00 | robu.in |
