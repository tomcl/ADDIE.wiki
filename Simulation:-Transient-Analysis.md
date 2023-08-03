## Overview

Text - limitations of current algorithm

## Circuits without Capacitors or Inductors

When dealing with circuits that are comprised of resistors, diodes, operational amplifiers, and voltage/current sources only, the simulation process is relatively straightforward. It involves performing a DC Analysis at multiple time points, resulting in a time-domain simulation. The algorithm employed
follows these steps: 

1. The values of sine wave voltage sources are computed for each time point.
2. Modified nodal analysis is executed to analyse the circuit’s behaviour at each specific time.

Iterating through these calculations allows the simulation to accurately capture the circuit’s response over time.



## Circuits with one Capacitor or Inductor

When we simulate first-order components, we require a distinct algorithm which differs from the one used for circuits without reactive components. These circuits require additional specification specific calculations. The algorithms for simulating the first order circuits are outlined in the Imperial College First Year ADC module and are summarized below:

• Output is always steady-state + transient, where:

    – Steady-state: same frequency as the input; new amplitude and phase offset are determined using frequency response
    – Transient is always of the form A$\(e^{-\frac{t}{\tau}}\)$.

• $\tau$ is equal to $R_{th}$ ∗ C or $\frac{L}{R_{th}}$ where $R_{th}$ is the Thevenin resistance seen by C or L


### (I) Finding the Thevenin Resistance
Text

### (II) Finding the Steady-State
Text

### (III) Finding the High Frequency (HF) Gain
Text

### (IV) Finding the Amplitude (A) of the transient
Text

### (V) Finding the timesteps
Text

## Visualisation of Results
Text