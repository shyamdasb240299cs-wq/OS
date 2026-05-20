# OS Lab Project

Name: Shyamdas N

Semester: 4

This repository contains the Operating Systems lab project for eXpOS, an experimental OS built around the XSM (eXperimental String Machine) platform.

## Project Overview

The project demonstrates the design and implementation of multiple OS-related components, including:

- An `ExpL` compiler for the experimental programming language used by the OS.
- An `SPL` compiler for the system programming language used in XSM-based OS implementation.
- An `XSM` simulator for running and debugging machine code on a simulated instruction set architecture.
- An `XFS` interface for managing a simulated file system stored in a binary disk image.

## Repository Structure

- `expl/` - ExpL compiler source code and supporting files.
- `spl/` - SPL compiler source code and supporting files.
- `xsm/` - XSM simulator source code and loader code.
- `xfs-interface/` - XFS filesystem interface and disk utilities.
- `stages/` - Stage-specific OS programs, compiled outputs, and test files for lab assignments.

## Build Instructions

To build all project components from the repository root:

```bash
make
```

To clean all generated files:

```bash
make clean
```

## Component Usage

- `expl/`:
  - Build with `make` inside `expl/`
  - Run with `./expl <path-to-file>`

- `spl/`:
  - Build with `make` inside `spl/`
  - Run with `./spl <path-to-file>`

- `xsm/`:
  - Build with `make` inside `xsm/`
  - Run with `./xsm [--timer #1] [--disk #2] [--console #3] [--debug]`

- `xfs-interface/`:
  - Build with `make` inside `xfs-interface/`
  - Run with `./xfs-interface`
  - Use `help` inside the interface to see filesystem commands.

## Notes

- This project is built using GCC, Flex/Lex, and Bison/Yacc.
- `xfs-interface` additionally requires `libreadline-dev` for command-line interaction.

## Author

Shyamdas N

Semester 4, Operating Systems Lab
