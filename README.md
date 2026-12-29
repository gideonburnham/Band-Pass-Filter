# Band-Pass-Filter

**University of Utah | ECE 2285 Final Project | December 2026**  
**Project team:** Gideon Burnham and Tyne Sharkey

## Overview

Designed, simulated, built, and tested an analog band-pass filter combining an RC high-pass stage, a 2N3904 BJT common-emitter amplifier, and an RC low-pass stage. The goal was to amplify signals near the desired frequency range while attenuating lower- and higher-frequency signals.

The project included LTspice frequency-response simulations, breadboard construction, oscilloscope measurements, and comparison of predicted and measured behavior.

## Circuit Architecture

**Input → RC high-pass stage → BJT amplifier → RC low-pass stage → Output**

A resistor network biases the transistor, while coupling capacitors help isolate DC bias from the signal path. The RC networks shape the frequency response; the transistor stage provides gain.

## Design and Simulation

- Selected resistor and capacitor values using first-order RC cutoff-frequency estimates.
- Simulated the circuit in **LTspice** using AC sweeps to inspect magnitude and phase response.
- Adjusted component values after discovering that the amplifier and adjacent stages loaded the filters, changing their effective impedances and cutoff frequencies.

## Physical Implementation and Testing

Built the circuit on a breadboard and tested it with a waveform generator, DC bench supply, and oscilloscope. Measured input and output amplitudes across frequencies from **100 Hz to 200 kHz** and calculated voltage gain and gain in decibels.

### Measured Results

| Metric | Result |
|---|---|
| Peak measured voltage gain | Approximately **1.80 V/V** |
| Peak measured gain | Approximately **5.11 dB** |
| Frequency of peak measured gain | **9 kHz** |
| Measurement sweep | **100 Hz–200 kHz** |

The measured response showed a gain peak near 9 kHz and decreasing gain at lower and higher frequencies. The full frequency-response data and experimental Bode plot are included in the design review.

## Engineering Challenges and Lessons

The largest challenge was **interaction between the filter stages and the BJT amplifier**. Initial cutoff-frequency calculations assumed resistances that differed from the effective impedances in the assembled circuit. LTspice sweeps and physical measurements helped guide component changes and verify the final response.

This project reinforced the importance of accounting for loading, transistor biasing, practical component behavior, and measurement when moving from theoretical calculations to working hardware.

## Documentation

- [Final Design Review](documentation/Final-Design-Review.pdf): circuit schematic, simulation plots, breadboard photos, oscilloscope captures, measurement table, and experimental Bode plot.

> **Note:** This was a collaborative course project by Gideon Burnham and Tyne Sharkey. The report documents the team's work.
