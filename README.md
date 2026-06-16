# Falling Rod Simulation

This project is a numerical simulation of a falling rod.

The simulation is based on the paper:

V. Oliveira, "Experiments with a falling rod," American Journal of Physics, 2016.

## Purpose

The purpose of this project is to study how the bottom end of a rod moves when the rod falls.

The motion can be different depending on the initial angle and friction.

The bottom end can:

* stay at the same position
* move forward
* move backward first and then move forward

## Files

* `falling_rod_from_scratch.ipynb`
  Jupyter Notebook file

* `falling_rod_from_scratch.py`
  Python code

* `paper_reproduction_steel.png`
  Simulation result for steel

* `paper_reproduction_cloth.png`
  Simulation result for cloth

* `paper_reproduction_marble.png`
  Simulation result for marble

* `paper_reproduction_summary.csv`
  Summary of the simulation results

* `falling_rod_validation.txt`
  Simple comparison with the original paper

## Method

Before slipping starts, the bottom end is treated as a fixed point.

The friction force and normal force are calculated first.

Slipping starts when the required friction force becomes larger than the maximum static friction.

After slipping starts, the angular acceleration and the horizontal acceleration of the bottom end are calculated.

The motion is calculated with a finite-difference method.

The time step is:

```text
0.001 s
```

## Parameters

The simulation uses three surfaces:

* cloth
* marble
* steel

Each surface has different static and kinetic friction coefficients.

The initial angles are also based on the values used in the paper.

## Results

The simulation showed three main types of motion:

* no slip
* forward slip
* backward slip followed by forward slip

The general shapes of the graphs were similar to the graphs in the original paper.

However, the results are not exactly the same because this code was made again from the equations and method explained in the paper.

## Reference

V. Oliveira, "Experiments with a falling rod," American Journal of Physics, Vol. 84, No. 2, 2016.
