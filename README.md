# Thermal dynamic model of a two-zone villa room: bedroom and bathroom

Project for the course EVA_CE4IB, Dynamic Models for Building Energy Management (Prof. C. Ghiaus).

**Author:** Mohamad Youness

**Run online:** [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/MohamadYouness0/EVA_CE4IB-Project/HEAD?labpath=EVA_report.ipynb)

## Contents

Two-zone thermal network (26 nodes, 35 branches, 7 capacities): bedroom and ensuite bathroom
of a villa near Zurich. Exterior walls with external insulation, two windows, a partition with
a closed door, infiltration and P-controllers. The report covers the model, the steady state
(DAE vs state space), the step response, the response to the weather of Dübendorf and an
optimization of the window glazing.

## Files

- `EVA_report.ipynb`: the report
- `TC_villa.csv`: thermal circuit (A, G, C, b, f, y), course format
- `dm4bem.py`: course module by C. Ghiaus
- `CHE_ZH_Dubendorf.AP.066099_TMYx.2011-2025.epw`: weather data (climate.onebuilding.org)
- `floor_plan.png`, `elevation.png`: drawings of the building
- `circuit.png`: thermal circuit
- `environment.yml`: dependencies for MyBinder
