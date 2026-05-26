# OoO Superscalar CPU (Unfinished)

## Overview

This project is a learning-focused **out-of-order (OoO), superscalar CPU design** built in **Logisim**. It explores advanced CPU concepts such as instruction-level parallelism, register renaming, reservation stations, and reorder buffering.

The design prioritizes experimentation and understanding over performance or completeness.

A key architectural limitation: **instruction fetch is serial (1 byte per cycle)**, which significantly constrains throughput and simplifies early-stage control logic.

---

## Goals of the Project

* Learn how modern OoO CPUs are structured internally
* Experiment with superscalar execution in a visual simulation environment
* Build and connect core CPU subsystems manually
* Understand hazards, renaming, and scheduling in hardware form

---

## Architecture Summary

### Core Style

* Out-of-order execution
* Superscalar dispatch (multiple instructions in-flight)
* In-order fetch (serial byte-by-byte fetch)
* Centralized scheduling via reservation stations

### Pipeline (conceptual, rough)

1. Fetch (serial byte stream, also simple branch prediction here)
2. Decode
3. Register Rename
4. Dispatch
5. Reservation Stations
6. Execution Units

   * ALU
   * Load/Store Unit (LSU)
   #### later:
   * mul/div unit
   * FPU
8. Write-back
9. Reorder Buffer commit

---

## Implemented Components

### Execution & Datapath

* ALU
* Load/Store Unit (LSU)

### Instruction Management

* Decoder (pre-rename stage)
* Register Renaming unit
* Reservation Stations
* Dispatcher
* fetch unit
  
### Register System

* Physical Register File (PRF)
* Physical Flags Register File
* Reorder Buffer (ROB)

---

## Partially Implemented / Incomplete

* Arbitration logic between units 
* Full pipeline interconnect wiring
* I/O system integration
* Debugging and observability tooling
* Final hazard resolution edge cases

---

## Known Design Limitations

* Serial instruction fetch bottlenecks throughput
* Logisim simulation performance limits large-scale execution
* Debug visibility is limited due to incomplete tracing system

---

## Design Notes

This CPU was intentionally built as a **learning platform rather than a production-grade design**.

Key learning areas explored:

* Register renaming vs architectural state separation
* OoO execution using reservation stations
* ROB-based in-order retirement
* Superscalar dispatch mechanics
* Hardware-level dependency tracking

---

## Future Work (If Continued)

* Complete wiring and arbitration network
* Improve hazard detection robustness
* Add pipeline visualization/debug bus
* Replace or extend Logisim with faster simulation backend

---

## Status

**Unfinished — functional core subsystems exist, but integration is incomplete.**
