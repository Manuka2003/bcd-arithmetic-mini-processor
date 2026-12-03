# BCD Arithmetic Mini-Processor

## Project Overview

This project involves designing and simulating a BCD (Binary Coded Decimal) Arithmetic Mini-Processor using Proteus Design Suite.

Developed as an individual academic project for the IE1044 – Digital Electronics module during the First Year, Second Semester of the Computer Systems Engineering degree at SLIIT.

The mini-processor performs three arithmetic operations on two single-digit BCD inputs: Addition, Subtraction, and Multiplication.

## Supported Operations

| Control Signal | Operation |
|---|---|
| 00 | Addition |
| 01 | Subtraction |
| 10 | Multiplication |

## Key Features

- BCD Addition with correction logic.
- BCD Subtraction using the Two's Complement technique.
- BCD Multiplication.
- Multiplexer-based operation selection.
- Input and intermediate result registers.
- Overflow detection for results exceeding 99.
- Individual component testing and integrated Proteus simulation.

## Design Components

- BCD Adder
- BCD Subtractor
- BCD Multiplier
- Multiplexer (MUX)
- Registers
- Overflow Detection Logic

## Software and Tools

- Proteus Design Suite
- Digital Logic Design
- Binary Coded Decimal (BCD) Arithmetic
- Digital Electronics

## Project Files

- `proteus/` – Proteus project and supporting simulation files.
- `docs/` – Original university assignment report.

## Project Testing

The arithmetic components were individually tested before integration. The complete mini-processor was simulated in Proteus using different arithmetic test cases, including overflow scenarios.

## Academic Information

- Module: IE1044 – Digital Electronics
- Academic Year: 2025
- Semester: First Year, Second Semester
- Project Type: Individual Academic Project
- Institution: Sri Lanka Institute of Information Technology (SLIIT)
