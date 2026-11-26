# Tcl Basics

📌 **Tcl** (Tool Command Language, pronounced "tickle") is a small interpreted scripting language. **Tk** is its toolkit for building GUIs. In electronics, Tcl is the language you use to **control EDA tools** like Vivado, Quartus and Synopsys.

## At a glance

| | |
|---|---|
| Full form | Tcl: Tool Command Language, Tk: ToolKit |
| Pronounced | Tcl: "tickle", Tk: "tee-kay" |
| File extension | `.tcl` |
| Type | Interpreted scripting language |
| Created | 1988, by John Ousterhout |
| Used for | GUIs (with Tk), prototypes, CGI scripts, automating tools |

## Where Tcl is used

- **EDA tools**: most chip and FPGA tools have a Tcl console. Every button click in the GUI is really a Tcl command, so a whole flow can be saved as a script.
- **GUIs**: Tk is the GUI toolkit behind Python's `tkinter`.
- **Testing and automation**: tools like Expect (scripting interactive programs) are built on Tcl.

```
 GUI click "Run Synthesis"
          │
          ▼
 Tcl command:  synth_design -top top
          │
          ▼
 Same command saved in run.tcl  →  run the whole flow with one script
```

## Syntax basics

📌 In Tcl, **everything is a string** and every line is `command arg1 arg2 ...`.

```tcl
# Variables: set to assign, $ to read
set name "Verilog"
puts "Hello $name"            ;# Hello Verilog

# Math needs expr
set sum [expr {2 + 3}]
puts $sum                     ;# 5

# [ ] runs a command and uses its result
puts [string length $name]    ;# 7

# if / else
if {$sum > 4} {
    puts "big"
} else {
    puts "small"
}

# Loop over a list
foreach file {top.v adder.v tb.v} {
    puts "Reading $file"
}

# Procedure (function)
proc add {a b} {
    return [expr {$a + $b}]
}
puts [add 4 5]                ;# 9
```

| Symbol | Meaning | Example |
|---|---|---|
| `$` | Read a variable | `$name` |
| `[ ]` | Run a command, use its result | `[expr {1 + 2}]` |
| `{ }` | Group text, no substitution inside | `{$name}` stays as `$name` |
| `" "` | Group text, substitution happens | `"Hi $name"` |
| `#` | Comment (at the start of a command) | `# note` |
| `;#` | Comment after a command on the same line | `puts hi ;# note` |

## Key takeaways

- Tcl is a simple scripting language; Tk adds GUIs.
- Every line is a command followed by arguments, and every value is a string.
- `$` reads, `[ ]` runs, `{ }` groups without substitution.
- In VLSI and FPGA work, Tcl is used to script the design tools.

## Quick questions

1. How do you add two numbers in Tcl?
   - `expr {2 + 3}`, usually inside `[ ]`: `set s [expr {2 + 3}]`.
2. What does `puts {$name}` print?
   - `$name` literally, because `{ }` stops substitution.
3. Why do EDA tools use Tcl?
   - Every GUI action maps to a Tcl command, so a full design flow can be saved and rerun as a script.
