# marie-riscv-architecture-analysis
Comparative analysis of MARIE and 64-bit RISC-V processor architectures.
# MARIE vs. RISC-V: Instruction Cycles, Assembly Execution, and Processor Architecture

A research paper and technical walkthrough exploring foundational computer organization through the **MARIE** (Machine Architecture that is Really Intuitive and Easy) teaching model and comparing it with **64-bit RISC-V (`RV64I`)** processor design.

> **Course Context:** Originally written for **CIS 386 – Computer Organization** (Submitted November 29, 2026).

---

## Overview

This project breaks down how low-level instructions move across hardware components during program execution—starting with the difference between **computer architecture** (programmer-visible design) and **computer organization** (physical hardware and control wiring), and building up to modern processor concepts.

### What's Covered
* **Architecture vs. Organization & Von Neumann Basics:** How the CPU, main memory, I/O, and system bus work together, and why simplified teaching models like MARIE make hardware behavior easier to trace.
* **MARIE Hardware & Registers:** Breakdown of MARIE's 16-bit architecture, 4K-word (12-bit addressed) memory, and core components (`AC`, `PC`, `IR`, `MAR`, `MBR`, `InREG`, `OutREG`, `ALU`, and Control Unit).
* **Instruction Cycle & RTN Trace:** Step-by-step walkthrough of the **Fetch–Decode–Execute** loop, common instructions (`Load`, `Store`, `Add`, `Subt`, `Input`, `Skip Cond`), and a 7-step Register Transfer Notation (RTN) trace of `Add X`.
* **MARIE Assembly Walkthrough:** Execution trace of an assembly program that reads two inputs, adds them (and notes how `Subt X` behaves), stores the result, and outputs the value.
* **MARIE vs. RISC-V (`RV64I`):** Comparison across instruction set complexity, registers, memory addressing, execution/pipelining, and real-world applications, plus practical architectural upgrades.

---

## Files in This Repository
* `CIS 386 – COMPUTER ORGANIZATION (research paper).pdf` — Full research paper, diagrams, assembly trace table, and references.
* `README.md` — Project summary and navigation guide.

---

## Key Takeaways
* Tracing register transfers (`MAR` / `PC` for addresses vs. `MBR` / `IR` / `AC` for data and instructions) makes it clear how high-level logic translates into timed hardware control signals.
* Comparing MARIE with 64-bit RISC-V highlights *why* modern processors rely on larger register files, wider addressing, caches, and pipelining rather than waiting on main memory at every step.

---

## References Included in the Paper
1. L. Null and J. Lobur, *The Essentials of Computer Organization and Architecture* (5th ed.), Jones & Bartlett Learning.
2. E. Bosworth, *"MARIE CPU and Main Memory Architecture"*, Diagram 1.
3. Pennsylvania State University, *A Guide to the MARIE Machine Simulator Environment (CMPSC 312)*.
4. A. Waterman, *"Design of the RISC-V Instruction Set Architecture"*, Ph.D. dissertation, UC Berkeley, 2016.[Uploading CIS 386 – COMPUTER ORGANIZATION (research paper).pdf…]()
