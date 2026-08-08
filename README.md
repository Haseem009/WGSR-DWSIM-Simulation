# WGSR-DWSIM-Simulation
# Water-Gas Shift Reaction (WGSR) Simulation Using DWSIM

## Project Overview

This project presents a process simulation of the **Water-Gas Shift Reaction (WGSR)** using **DWSIM**. The simulation was developed to study the behavior of the reaction system and evaluate process conditions using a Gibbs reactor-based flowsheet.

The simulated process includes:

* Mixed feed stream
* Gibbs reactor
* Cooler
* Gas-liquid separator
* Water and carbon monoxide streams
* Product stream analysis

## Process Flowsheet

**Feed → Gibbs Reactor → Cooler → Gas-Liquid Separator → Products**

The Gibbs reactor was operated using a **defined outlet temperature of 600 °C** with a **1 bar pressure drop**. The reactor calculation mode was set to **Defined Temperature**.

## Simulation Results

| Parameter                  |         Result |
| -------------------------- | -------------: |
| Reactor outlet temperature |         600 °C |
| Reactor pressure drop      |          1 bar |
| Cooler outlet temperature  |         400 °C |
| Cooler heat removed        |     706.982 kW |
| E1 Energy Flow             |     3360.31 kW |
| CO feed temperature        |          25 °C |
| CO feed pressure           |    1.01325 bar |
| CO mass flow               |      3600 kg/h |
| CO molar flow              | 128.525 kmol/h |
| Water mass flow            |      3600 kg/h |
| Water molar flow           |  199.83 kmol/h |

The simulation output reports a cooler heat removal of **706.982 kW** and an E1 energy flow of **3360.31 kW**.

## Key Process Streams

The reported mixed stream has a temperature of **19.3636 °C**, pressure of **1.01325 bar**, mass flow of **7200 kg/h**, and molar flow of **328.355 kmol/h**.

The reported top product stream has a temperature of **600 °C**, pressure of **0.01325 bar**, mass flow of **7200.12 kg/h**, and molar flow of **328.262 kmol/h**.

## Reactor Analysis

The Gibbs reactor calculated an initial Gibbs energy of **-23483.3 kW** and a final Gibbs energy of **-26426.9 kW** under the specified simulation conditions.

## Software Used

* **DWSIM**
* Process simulation
* Gibbs free-energy minimization approach
* Process equipment modelling

## Project Files

The `results` folder contains the exported simulation results and property table from DWSIM.

## Skills Demonstrated

* Process Simulation
* DWSIM
* Chemical Reaction Modelling
* Gibbs Reactor Modelling
* Process Equipment Analysis
* Heat & Energy Balance Interpretation
* Process Flow Diagram Development
* Chemical Engineering Process Analysis
