# EDA_IC_Learning

[![CI](https://github.com/YenchuLo/EDA_IC_Learning/actions/workflows/ci.yml/badge.svg)](https://github.com/YenchuLo/EDA_IC_Learning/actions/workflows/ci.yml)

## Purpose

Hands-on learning projects in EDA, digital IC design, and 3D IC, built as a portfolio for industry roles in physical design methodology, EDA R&D, and design verification.

## Requirements

- TBD. Planned tools include a C++17 compiler and CMake for `eda-algorithms/`, Verilator and cocotb for `digital-design/` and `sv-verification/`, OpenLane 2 for `openlane/`, and Python 3 plus Tcl for `scripts/`.

## Installation and usage

Install, build, and run commands are TBD.

## Testing

Test commands are TBD. CI currently runs clang-format on C++ files, Verible lint on Verilog/SystemVerilog files, and CMake configure/build/ctest when `eda-algorithms/CMakeLists.txt` exists.

## Repository structure

- `openlane/`: RTL-to-GDS flow experiments with OpenLane 2 on Sky130 (P&R, CTS, STA, IR drop, DRC/LVS).
- `scripts/`: Tcl and Python scripts for running flows and parsing reports (timing, IR drop, coverage).
- `digital-design/`: small RTL designs for classic digital design problems (synchronizers, async FIFO, Gray code, clock divider, FSM), each with a testbench.
- `eda-algorithms/`: C++ implementations of classic EDA algorithms and data structures, with subfolders `synthesis/`, `placement/`, `routing/`, `sta/`, `verification/`, and `power-grid/` (optional).
- `sv-verification/`: SystemVerilog verification projects (SVA, coverage, cocotb, UVM), e.g. an APB or AXI-lite slave and CDC cases.
- `notes/`: short write-ups of what I learned in each project.

## Environment variables

None for now.

## Results

Results such as layout screenshots, timing numbers, and test results will be added as projects are completed.

## Development workflow

Work on a branch with a `feat/`, `fix/`, `docs/`, or `chore/` prefix. Use Conventional Commits. AI agents never push directly to `main`; every agent change goes through a pull request. Yen-Chu may commit docs-only changes (`notes/`, README, typo fixes) directly to `main`. For his own practice code (algorithms, RTL, testbenches), a PR is encouraged so CI and an agent review can check it, but not required. PRs are squash-merged, so the PR title must be in English and follow Conventional Commits (`type(scope): summary`) because it becomes the commit on `main`. Delete the branch after merge.
