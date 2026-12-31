# EDA_IC_Learning

[![CI](https://github.com/YenchuLo/EDA_IC_Learning/actions/workflows/ci.yml/badge.svg)](https://github.com/YenchuLo/EDA_IC_Learning/actions/workflows/ci.yml)

Hands-on learning projects in EDA, digital IC design, and 3D IC, built as a portfolio for industry roles in physical design methodology, EDA R&D, and design verification.

## Folder overview

- `openlane/`: RTL-to-GDS flow experiments with OpenLane 2 on Sky130 (P&R, CTS, STA, IR drop, DRC/LVS).
- `scripts/`: Tcl and Python scripts for running flows and parsing reports (timing, IR drop, coverage).
- `digital-design/`: small RTL designs for classic digital design problems (synchronizers, async FIFO, Gray code, clock divider, FSM), each with a testbench.
- `eda-algorithms/`: C++ implementations of classic EDA algorithms and data structures, with subfolders `synthesis/`, `placement/`, `routing/`, `sta/`, `verification/`, and `power-grid/` (optional).
- `sv-verification/`: SystemVerilog verification projects (SVA, coverage, cocotb, UVM), e.g. an APB or AXI-lite slave and CDC cases.
- `notes/`: short write-ups of what I learned in each project.

## Projects and results

Results such as layout screenshots, timing numbers, and test results will be added as projects are completed.
