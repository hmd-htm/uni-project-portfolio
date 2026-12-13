
# IBAN Calculator — RISC-V Assembly

## Overview

This project involved developing a German IBAN calculator using RISC-V Assembly as part of the Programming 2 course at Saarland University.

The objective was to implement the functionality required to generate and validate German International Bank Account Numbers (IBANs) using low-level assembly programming.

The project provided practical experience with processor-level programming, register operations, memory handling, string processing and arithmetic algorithms.

## Project Features

The project consisted of four main tasks:

### 1. Extract Bank Information

Implemented functionality to extract the bank code (BLZ) and bank account number (KNR) from a German IBAN.

### 2. Remainder Calculation

Implemented a routine to calculate the remainder of large decimal numbers represented as strings.

This required handling numbers that could exceed the capacity of standard machine registers.

### 3. IBAN Checksum Validation

Implemented functionality to validate the check digits of a German IBAN using the MOD-97 checksum calculation.

### 4. IBAN Generation

Implemented functionality to generate a valid German IBAN from a given bank code (BLZ) and bank account number (KNR), including the calculation of the required check digits.

## Technologies & Tools

- **Programming Language:** RISC-V Assembly
- **Architecture:** RISC-V
- **Simulator:** Venus
- **Development Environment:** Visual Studio Code
- **Version Control:** Git

## Technical Concepts

During this project, I worked with several low-level programming concepts:

- Register-based programming and arithmetic operations.
- Memory management and buffer handling.
- Subroutine implementation and function calling conventions.
- String manipulation and numerical calculations.
- Handling large numbers through modular arithmetic.
- Debugging assembly programs.

## Key Learning Outcomes

This project strengthened my understanding of low-level programming and computer architecture.

It provided practical experience translating mathematical algorithms into assembly instructions while working with limited hardware resources.

I also gained a better understanding of how registers, memory and processor instructions interact when implementing software at a low level.

## Project Information

- **Course:** Programming 2
- **Project:** 1 — IBAN Calculator
- **Institution:** Saarland University
- **Semester:** Summer Semester 2026

---

*This repository entry documents my individual work and the technical concepts involved. It does not contain the original university assignment solution or restricted course materials.*
