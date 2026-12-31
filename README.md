# cpu-16bit

A 16-bit CPU built with HDL hardware description language. This project implements fundamental logic gates and sequential components to build a complete 16-bit architecture.

## Gates Implemented

- **Not** - Single-input inverter
- **And** - Two-input AND gate
- **Or** - Two-input OR gate
- **Xor** - Two-input XOR gate
- **Mux** - 2-way multiplexer
- **DMux** - 1-to-2 demultiplexer
- **16-bit** - 16-bit chips (including full adder, ALU, etc.)
- **MultiWay** - Multi-way gate extension

## Project Structure

```
And/
DMux/
Mux/
Not/
Or/
Xor/
16bit.hdl
And.hdl
DMux.hdl
MultiWay.hdl
Mux.hdl
Not.hdl
Or.hdl
Xor.hdl
```

Each gate is implemented using the HDL language and can be simulated using the HDL simulator.

## Usage

Clone the repository and use the HDL simulator to test each component. The 16-bit chips build upon the basic gates to create more complex arithmetic and logic units.