# Design Representation

📌 The same circuit can be described in three ways: **what it does** (behavioral), **what it is made of** (structural) and **how it sits on silicon** (physical). Each one can be detailed at different levels.

## The Y-diagram

The three domains are drawn as the three arms of a **Y** (the Gajski-Kuhn Y-diagram). Moving toward the center means more detail.

```
        Behavioral                    Structural
   (programs, specs,             (gates, adders,
    truth tables)                 registers)
            \                       /
             \                     /
              \                   /
               \                 /
                \_______________/
                        |
                        |
                        |
                    Physical
            (transistors, layout,
             cells, chips, boards)
```

| Domain | Answers | Examples |
|---|---|---|
| Behavioral | What does it do? | Programs, specifications, truth tables |
| Structural | What parts is it made of? | Gates, adders, registers |
| Physical | Where is it on the chip? | Transistors and layout, cells, chips and boards |

## Behavioral representation

Describes how the design should **respond to inputs**, without saying how it is built. It can be given as:

- Boolean equations;
- a truth table of inputs and outputs;
- an algorithm in a normal language like C;
- an algorithm in an HDL like Verilog or VHDL.

## Example: full adder

A full adder adds three bits.

- Inputs: `A`, `B` and a carry in `C`
- Outputs: sum `S` and carry out `Cy`

### Truth table

| A | B | C | S | Cy |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Boolean equations

```
S  = A.B'.C' + A'.B'.C + A'.B.C' + A.B.C  =  A ⊕ B ⊕ C
Cy = A.B + A.C + B.C
```

- `S` is 1 when an **odd** number of inputs are 1.
- `Cy` is 1 when **at least two** inputs are 1.

### Behavioral Verilog (equations)

```verilog
module full_adder (S, Cy, A, B, C);   // like a function in C++
    input  A, B, C;
    output S, Cy;

    assign S  = A ^ B ^ C;                    // ^ is XOR
    assign Cy = (A & B) | (B & C) | (C & A);  // & is AND, | is OR
endmodule
```

An even shorter behavioral version lets the tool work out the logic:

```verilog
assign {Cy, S} = A + B + C;   // 2-bit result: carry and sum
```

### Structural Verilog (gates)

The same adder, built by connecting gates with wires:

```verilog
module full_adder_gates (S, Cy, A, B, C);
    input  A, B, C;
    output S, Cy;
    wire   t1, t2, t3;

    xor (S, A, B, C);       // first port is the output
    and (t1, A, B);
    and (t2, B, C);
    and (t3, C, A);
    or  (Cy, t1, t2, t3);
endmodule
```

```
 A ──┐
 B ──┼──[XOR]──────────────── S
 C ──┘

 A, B ──[AND]── t1 ──┐
 B, C ──[AND]── t2 ──┼──[OR]── Cy
 C, A ──[AND]── t3 ──┘
```

| | Behavioral | Structural |
|---|---|---|
| Describes | Function | Connection of parts |
| Code | `assign` with operators | Gate or module instances and wires |
| Easier to write | ✅ | ❌ |
| Closer to hardware | ❌ | ✅ |

## Testing it with a testbench

A testbench is Verilog code that **drives inputs and prints outputs**. It is only for simulation, it never becomes hardware.

```verilog
module tb;
    reg  A, B, C;           // reg: we assign these
    wire S, Cy;             // wire: driven by the adder
    integer i;

    full_adder uut (S, Cy, A, B, C);   // unit under test

    initial begin
        for (i = 0; i < 8; i = i + 1) begin
            {A, B, C} = i;              // try all 8 input combinations
            #10 $display("%b %b %b -> S=%b Cy=%b", A, B, C, S, Cy);
        end
    end
endmodule
```

📌 You can run this free in the browser on EDA Playground (see [0 Intro](../0%20Intro.md)) and compare the output with the truth table.

## Key takeaways

- Three domains: behavioral (what), structural (parts), physical (layout). Drawn as a Y-diagram.
- Behavioral can be equations, truth tables or HDL algorithms.
- The full adder: `S = A ⊕ B ⊕ C`, `Cy = AB + BC + CA`.
- The same circuit can be written behaviorally with `assign` or structurally with gates.
- A testbench checks the design in simulation.

## Quick questions

1. A design is written as connected adders and registers. Which domain is that?
   - Structural.
2. In `xor (S, A, B, C);` which signal is the output?
   - `S`, because the first port of a gate primitive is the output.
3. Why are the testbench inputs `reg` and the outputs `wire`?
   - The testbench assigns the inputs itself (`reg`), while the outputs are driven by the adder (`wire`).
