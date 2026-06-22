# RISC-V 5-Stage Pipelined Processor Study

## Overview

This repository contains study notes, architectural analysis, and implementation exploration of a RISC-V 5-stage pipelined processor. The work focuses on understanding processor organization, instruction execution flow, pipelining techniques, and hazard handling mechanisms using Verilog HDL and Vivado Design Suite.

## Objectives

* Understand the architecture of a RISC-V processor.
* Study the operation of a 5-stage instruction pipeline.
* Analyze hazard detection and resolution mechanisms.
* Explore RTL implementation concepts using Verilog.
* Gain practical exposure to processor design methodologies.

## Pipeline Stages Studied

### Instruction Fetch (IF)

* Program Counter (PC) generation
* Instruction memory access
* Sequential instruction fetching

### Instruction Decode (ID)

* Instruction decoding
* Register file access
* Immediate generation
* Control signal generation

### Execute (EX)

* ALU operations
* Branch address calculation
* Arithmetic and logical instruction execution

### Memory Access (MEM)

* Data memory read and write operations
* Load and store instruction handling

### Write Back (WB)

* Writing results back to the register file
* Completion of instruction execution

## Key Modules Analyzed

* Control Unit
* ALU Control Unit
* Register File
* Instruction Memory
* Data Memory
* Forwarding Unit
* Hazard Detection Unit
* Pipeline Registers
* Program Counter Logic

## Concepts Explored

### Pipelining

Studied how multiple instructions are executed concurrently using a 5-stage pipeline to improve processor throughput.

### Data Hazards

Analyzed Read-After-Write (RAW) dependencies and techniques used to resolve them.

### Forwarding

Studied forwarding paths used to reduce pipeline stalls and improve performance.

### Stalling

Examined hazard detection mechanisms and stall generation for unresolved dependencies.

### Control Hazards

Explored branch-related hazards and their impact on pipeline execution.

## Tools Used

* Verilog HDL
* Vivado Design Suite

## Learning Outcomes

* Developed a strong understanding of processor architecture and instruction execution.
* Gained familiarity with RTL-level hardware design concepts.
* Understood hazard detection, forwarding, and stalling mechanisms in pipelined processors.
* Strengthened knowledge of computer architecture and digital design principles.

## Disclaimer

This repository is intended for educational and learning purposes. The work focuses on studying and understanding the architecture and implementation of a RISC-V pipelined processor as part of academic learning activities.

