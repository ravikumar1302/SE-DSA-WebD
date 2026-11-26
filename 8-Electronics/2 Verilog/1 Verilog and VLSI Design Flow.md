# Verilog and VLSI Design Flow

📌 **Verilog** is a **Hardware Description Language (HDL)**. You use it to describe what a digital circuit should do, simulate it, and then let CAD tools turn it into real hardware. It is the main language of **VLSI** (Very Large Scale Integration) design.

## At a glance

| | |
|---|---|
| Type | Hardware Description Language |
| File extension | `.v` (headers: `.vh`) |
| First appeared | 1984 |
| Standard | IEEE 1364, now part of SystemVerilog (IEEE 1800) |
| Paradigm | Structured |
| Similar language | VHDL |

## What Verilog is used for

- **Describe** the behavior or structure of a circuit.
- **Model** combinational circuits (output depends only on inputs, like an adder) and sequential circuits (output also depends on stored state, like a counter).
- **Verify**: write **testbenches** that give inputs and check outputs in simulation.
- **Synthesize**: tools convert the code into gates for a chip or an FPGA.

📌 Most designs are written at the **register-transfer level (RTL)**: data moving between registers through logic.

## Two design styles

| Style | You describe | Example |
|---|---|---|
| Behavioral | **What** the circuit does | `assign S = A ^ B ^ C;` |
| Structural | **How** it is built from smaller parts | Connect `xor` and `and` gates by wires |

Both are shown with a full adder in [Design Representation](2%20Design%20Representation.md).

## Why we need HDLs and CAD tools

- **Moore's law**: the number of transistors on a chip doubles about every 2 years (often quoted as 18 months).
- Growth is exponential, so chips now have **billions** of transistors.
- Designs must also balance **area, speed and power**, which often conflict.
- No one can design this by hand, so the industry uses:
  - a **standard design flow**;
  - **CAD tools** driven by HDL code;
  - a focus on **low power** and higher performance.

## VLSI design flow

The standard path from an idea to a chip:

```
 Specification        what the chip must do (inputs, outputs, speed, power)
       │
       ▼
 RTL design           write it in Verilog
       │
       ▼
 Simulation           testbench checks the logic  ◄──┐
       │                                             │ fix bugs
       ▼                                             │
 Synthesis            Verilog → gate netlist  ───────┘
       │
       ▼
 Layout               place and route the gates on silicon
       │
       ▼
 Testability and      timing checks, test patterns
 verification
       │
       ▼
 Fabrication          the chip is made
```

| Step | Output | Tool type |
|---|---|---|
| Specification | Document | None |
| RTL design | Verilog files | Editor |
| Simulation | Waveforms, pass or fail | Simulator (ModelSim, Icarus Verilog) |
| Synthesis | Gate-level netlist | Synthesis tool (Design Compiler, Vivado) |
| Layout | Physical layout (GDSII) | Place and route tool |
| Testability | Test patterns, timing report | Test and timing tools |

📌 For an **FPGA**, the last steps are different: instead of fabrication, the tool creates a **bitstream** that is loaded onto the FPGA.

## Key takeaways

- Verilog describes hardware, it does not run line by line like C++.
- Two styles: behavioral (what) and structural (how).
- Testbenches verify a design before it is built.
- Chip complexity (Moore's law) makes HDLs and CAD tools essential.
- Flow: specification, RTL, simulation, synthesis, layout, testing, fabrication.

## Quick questions

1. What is the difference between combinational and sequential circuits?
   - Combinational output depends only on current inputs. Sequential output also depends on stored state (flip-flops).
2. What does synthesis produce?
   - A gate-level netlist: the design as connected logic gates.
3. Why simulate before synthesis?
   - Bugs are cheap to fix in code and very expensive after the chip is made.
