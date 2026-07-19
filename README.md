# 32-bit Single-Cycle RV32I Processor

A Verilog implementation of a **32-bit Single-Cycle RISC-V (RV32I) Processor** based on the architecture presented in:

> **Digital Design and Computer Architecture: RISC-V Edition**  
> Sarah L. Harris and David Harris

This project implements a modular single-cycle RISC-V processor capable of executing a subset of the RV32I instruction set. The design includes separate instruction and data memories, a register file, ALU, control unit, immediate generator, and supporting datapath components.

---

## Features

- Verilog HDL implementation
- 32-bit Single-Cycle RV32I Processor
- Modular RTL design
- Register File
- Arithmetic Logic Unit (ALU)
- Main Decoder
- ALU Decoder
- Immediate Generator
- Program Counter (PC)
- Instruction Memory
- Data Memory
- Individual testbenches for each RTL module

---

## Implemented Instructions

| Type | Instructions |
|------|--------------|
| **R-Type** | ADD, SUB, SLT, SLTU, XOR, SRL, SRA, OR, AND |
| **I-Type** | LB, LH, LW, LBU, LHU, ADDI, SLTI, SLTIU, XORI, ORI, ANDI, SLLI, SRLI, SRAI |
| **S-Type** | SB, SH, SW |
| **B-Type** | BEQ |
| **U-Type** | LUI, AUIPC |

**Implemented:** 25 RV32I instructions

### Planned Instructions

- JAL
- JALR
- BNE
- BLT
- BGE
- BLTU
- BGEU

---

## Project Structure

```
.
├── rtl
│   ├── ALU.v
│   ├── ALU_decoder.v
│   ├── Control_Unit.v
│   ├── Core_Datapath.v
│   ├── Data_Memory.v
│   ├── Extend.v
│   ├── Instruction_Memory.v
│   ├── Main_Decoder.v
│   ├── PC.v
│   ├── Register_File.v
│   ├── Result_Mux.v
│   ├── Single_Cycle_Core.v
│   └── Single_Cycle_Top.v
│
├── tb
│   ├── ALU_tb.v
│   ├── Control_Unit_tb.v
│   ├── Core_Datapath_tb.v
│   ├── Data_Memory_tb.v
│   ├── Register_File_tb.v
│   ├── Single_Cycle_Core_tb.v
│   └── ...
│
├── README.md
└── LICENSE
```

---

## Processor Architecture

The processor consists of the following major components:

- Program Counter (PC)
- Instruction Memory
- Register File
- Immediate Generator
- ALU
- Main Decoder
- ALU Decoder
- Data Memory
- Result Multiplexer
- Core Datapath

---

## Simulation

Each RTL module includes an independent testbench for functional verification.

The complete processor can be simulated using:

```
tb/Single_Cycle_TB.v
```

---

## Learning Objectives

This project was developed to gain practical experience in:

- Verilog HDL
- RTL Design
- RISC-V RV32I Instruction Set Architecture
- Single-Cycle Processor Design
- Datapath and Control Unit Design
- Functional Verification using Verilog Testbenches

---

## Future Work

- Implement the remaining RV32I instructions
- Add additional assembly test programs
- Improve processor verification
- Port the design to SystemVerilog
- Develop a UVM-based verification environment
- Extend the processor to a pipelined architecture

---

## Reference

Sarah L. Harris and David Harris

**Digital Design and Computer Architecture: RISC-V Edition**

---

## License

This project is licensed under the MIT License.
