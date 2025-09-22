
# Moving Average Filter (MAF) Accelerator with UART Interface on Sky130

## Overview

This project implements a Moving Average Filter (MAF) accelerator in Verilog HDL with an integrated UART interface for serial communication. The design is synthesized and hardened using the SkyWater 130nm (Sky130) open-source PDK and integrated into the OpenFrame harness.

## Description

The MAF is a simple digital filter that smooths noisy input data by averaging recent samples. Both non-pipelined and pipelined versions are developed to compare performance. The UART interface enables external data to be received, processed by the filter, and transmitted back, demonstrating system-level integration.

The design is verified through simulation, synthesized with Yosys, and taken through place-and-route using OpenLane. Final outputs include simulation waveforms, synthesis reports, and layout (GDSII) for the Sky130 process.

## Tools

* Verilog HDL
* ModelSim/Verilator for simulation
* OpenLane (Yosys, OpenROAD, Magic, KLayout)
* SkyWater 130nm (Sky130) PDK
* Efabless OpenFrame harness

