# Full Subtractor using Verilog

## 📌 Project Description

This project implements a Full Subtractor using Verilog HDL.

A Full Subtractor is a combinational digital circuit that performs
subtraction of three single-bit binary inputs.

It subtracts:

    A - B - Bin

The circuit produces two outputs:

- Difference
- Borrow

## 🔹 Inputs

- A   → Minuend
- B   → Subtrahend
- Bin → Borrow input

## 🔹 Outputs

- Difference → Result of subtraction
- Borrow     → Borrow output

## 🔹 Features

- Three 1-bit inputs
- Difference output
- Borrow output
- Combinational logic
- Verilog HDL implementation
- Complete testbench
- Simulation support
- GTKWave waveform support

## 🔹 Block Diagram

```text
                 +--------------------+
       A ------->|                    |
       B ------->|  Full Subtractor   |----> Difference
       Bin ----->|                    |----> Borrow
                 +--------------------+