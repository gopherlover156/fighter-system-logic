# fighter-system-logic

A comprehensive simulation engine designed to handle complex system logic, fighter procedures, state management, and secure cryptographic operations. This repository serves as the core logic layer for simulating fighter system interactions, item management, and secure data handling.

## Description

`fighter-system-logic` is a simulation framework built in C that manages the intricate interactions within a fighter system environment. It integrates modules for handling fighter procedures, item and weapon logic, operational mode management, and secure cryptographic functions. The system is designed to model complex state transitions and secure data protocols relevant to advanced combat simulations.

## Features

*   **Fighter Procedures Management:** Logic for managing and executing fighter-specific procedures.
*   **Item and Weapon Logic:** Detailed simulation of item properties, weapon capabilities, and related item dynamics.
*   **Mode Management:** Robust system for managing various operational modes and state transitions within the simulation.
*   **Secure Cryptography:** Implementation of secure cryptographic operations, including signature generation, definitions, and potential TPM-based security interactions.
*   **Data and Profiling:** Modules for mathematical operations, data handling, and performance profiling.
*   **Video Capture Integration:** Context and logic for handling video capture operations within the system.

## System Modules

The repository is structured around several interconnected modules handling specific aspects of the simulation:

### 1. Fighter and Item Logic
This module manages the core entities of the simulation, focusing on combat and inventory mechanics.
*   **Item and Weapon Logic:** Manages the properties and interactions of items and weapons within the system (`item_weapon_logic.c`, `sawamura_item.c`).
*   **Fighter Procedures:** Defines and executes the specific procedural steps required for fighter actions (`fighter_procedures.c`).

### 2. System Management
This module handles the operational state and flow of the simulation.
*   **Mode Manager:** Controls the state management and transitions of the fighter system modes (`mode_manager.c`).

### 3. Cryptographic and Security Operations
This module implements secure protocols and hardware-level security interactions.
*   **Signature and Definitions:** Manages cryptographic definitions and signature operations (`sign_all.c`, `csr.h`, `idd_definitions.h`).
*   **TPM Integration:** Interfaces with Trusted Platform Module (TPM) related functions (`tpm2_linux.h`, `fwtpm_nv.h`).
*   **Secure Simulation:** Handles end-to-end secure messaging and simulation protocols (`pqc_mssim_e2e.c`).

### 4. Utilities and Data Processing
These modules provide foundational tools for the simulation.
*   **Math Operations:** General mathematical computations (`math_operations.c`).
*   **Profiling and Capture:** Logic related to performance tracking and video data handling (`prof_profiling_data.c`, `video_capture.c`, `video_capture_context.h`).

## Setup

This project is primarily written in C and requires a C compiler environment.

**Prerequisites:**
*   A C compiler (e.g., GCC).

**Compilation:**
To compile the system, navigate to the root directory and compile the source files:

```bash
gcc *.c -o fighter_system_logic
```

**Execution:**
Run the resulting executable:

```bash
./fighter_system_logic
```