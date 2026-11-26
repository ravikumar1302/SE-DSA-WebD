# Electronics - Introduction

## What is it

The coding side of electronics: languages used to **describe hardware** (Verilog) and to **script the tools** that turn that description into a chip or an FPGA design (Tcl).

## Why it matters

Chips are not drawn by hand anymore. A designer writes the hardware as code, simulates it, then CAD tools convert it into gates and a physical layout. Knowing these languages helps in VLSI, FPGA and embedded roles. It also shows how software ideas (modules, testing, scripting) are reused in hardware.

| Software world | Hardware world |
|---|---|
| Programming language (C++, JS) | Hardware Description Language (Verilog, VHDL) |
| Function | Module |
| Unit test | Testbench |
| Compiler | Synthesis tool |
| Build script (bash, npm scripts) | Tcl script for the EDA tool |

## Topics

| # | Note | Covers |
|---|---|---|
| 1 | [Tcl Basics](1%20Tcl-Tk/1%20Tcl%20Basics.md) | What Tcl and Tk are, syntax basics, where Tcl is used in EDA tools |
| 2 | [Verilog and VLSI Design Flow](2%20Verilog/1%20Verilog%20and%20VLSI%20Design%20Flow.md) | What Verilog is, design styles, Moore's law, VLSI design flow |
| 3 | [Design Representation](2%20Verilog/2%20Design%20Representation.md) | Y-diagram, behavioral vs structural vs physical, full adder in Verilog, testbench |

## Resources

- Tcl documentation: https://www.tcl-lang.org/doc
- Verilog tutorial: https://www.chipverify.com/tutorials/verilog
- Online Verilog simulator (no install): https://www.edaplayground.com
