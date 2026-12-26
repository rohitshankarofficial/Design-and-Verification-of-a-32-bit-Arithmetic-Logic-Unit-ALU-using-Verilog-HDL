# Design and Verification of a 32-bit Arithmetic Logic Unit (ALU) using Verilog HDL

![Language](https://img.shields.io/badge/HDL-Verilog-blue)
![Domain](https://img.shields.io/badge/Domain-Frontend%20VLSI-green)
![Architecture](https://img.shields.io/badge/Architecture-32--bit-orange)
![Status](https://img.shields.io/badge/Status-Design%20and%20verification%20planned-lightgrey)

**Author:** Rohit Shankar  
**Domain:** Silicon Hardware Engineering | RTL Design | ASIC Design & Verification  
**Project:** 01 — Frontend VLSI Project Series

## 1. Project overview

This project aims to design and functionally verify a synthesizable 32-bit Arithmetic Logic Unit (ALU) using Verilog HDL. The ALU performs arithmetic, bitwise logical, shift and comparison operations on two 32-bit operands, with a 4-bit operation-select input and four status flags.

An ALU is a fundamental component of a CPU datapath. This project establishes a practical foundation for developing larger RTL systems, including an RV32I RISC-V processor, pipelined CPU and system-on-chip (SoC).

> **Project status:** This README defines the proposed design and verification specification. RTL implementation, simulation, synthesis and measured results are pending. No completed tests or performance results are claimed.

## 2. Objectives

- Develop clean, synthesizable combinational RTL using Verilog HDL.
- Implement 12 arithmetic, logic, shift and comparison operations.
- Generate zero, carry/no-borrow, negative and signed overflow flags.
- Understand two's-complement arithmetic and signed versus unsigned behavior.
- Develop a self-checking testbench with directed and randomized inputs.
- Test corner cases, including overflow, carry, borrow and shift boundaries.
- Inspect simulation waveforms, synthesized hardware and resource utilization.
- Create a reusable ALU block for subsequent RISC-V processor projects.

## 3. Design specifications

| Parameter | Specification |
| --- | --- |
| Data width | 32 bits |
| Operands | Two 32-bit inputs, A and B |
| Control input | 4-bit operation selector |
| Result | 32 bits |
| Supported operations | 12 |
| Status flags | Zero, Carry, Negative, Overflow |
| Circuit type | Purely combinational |
| Clock and reset | Not required |
| RTL language | Verilog HDL |
| Main EDA tool | AMD Vivado |
| Verification | Self-checking Verilog testbench |
| Arithmetic behavior | Results truncated to 32 bits |

## 4. Proposed architecture

```mermaid
flowchart TD
    A["Operand A [31:0]"] --> AR["Arithmetic unit"]
    B["Operand B [31:0]"] --> AR
    A --> LG["Logic unit"]
    B --> LG
    A --> SH["Shift unit"]
    B --> SH
    A --> CMP["Comparison unit"]
    B --> CMP
    AR --> MUX["Result selection"]
    LG --> MUX
    SH --> MUX
    CMP --> MUX
    OP["ALU control [3:0]"] --> MUX
    MUX --> R["Result [31:0]"]
    R --> F["Zero and Negative flags"]
    AR --> C["Carry and Overflow flags"]
    OP --> C
```

The diagram presents a conceptual functional architecture. The final synthesized logic may share resources or be optimized by the synthesis tool. Arithmetic and logical blocks generate candidate results, and the opcode selects the required operation.

## 5. Proposed module interface

| Signal | Direction | Width | Description |
| --- | --- | --- | --- |
| `a` | Input | 32 | First operand |
| `b` | Input | 32 | Second operand |
| `alu_op` | Input | 4 | Operation-select control |
| `result` | Output | 32 | Selected operation result |
| `zero` | Output | 1 | Result is zero |
| `carry` | Output | 1 | Addition carry or subtraction no-borrow |
| `negative` | Output | 1 | Most significant result bit |
| `overflow` | Output | 1 | Signed addition/subtraction overflow |

## 6. Operation table

| Opcode | Operation | RTL expression / expected behavior |
| --- | --- | --- |
| 0000 | ADD | A + B |
| 0001 | SUB | A - B |
| 0010 | AND | A & B |
| 0011 | OR | A \| B |
| 0100 | XOR | A ^ B |
| 0101 | NOT | ~A |
| 0110 | SLL | A << B[4:0] |
| 0111 | SRL | A >> B[4:0] |
| 1000 | SRA | Signed arithmetic right shift by B[4:0] |
| 1001 | SLT | Signed A < signed B; result is 0 or 1 |
| 1010 | SLTU | Unsigned A < unsigned B; result is 0 or 1 |
| 1011 | EQ | A == B; result is 0 or 1 |
| 1100–1111 | Reserved | Result = 0; carry and overflow = 0 |

**Note:** These are custom internal control codes, not official RISC-V instruction encodings. Shift operations use only the lower five bits of operand B.

## 7. Status flag definitions

| Flag | Behavior |
| --- | --- |
| Zero (Z) | 1 when the 32-bit result equals zero |
| Negative (N) | Equal to result[31] |
| Carry (C) | ADD: unsigned carry-out; SUB: 1 when no unsigned borrow occurs |
| Overflow (V) | 1 when signed addition or subtraction exceeds the representable signed 32-bit range |

Proposed flag equations:

```text
Z = (result == 0)
N = result[31]
C_ADD = bit 32 of ({0, A} + {0, B})
C_SUB = (unsigned A >= unsigned B)
V_ADD = ~(A[31] XOR B[31]) AND (A[31] XOR result[31])
V_SUB =  (A[31] XOR B[31]) AND (A[31] XOR result[31])
```

For non-arithmetic operations, carry and overflow are cleared. The zero and negative flags always reflect the result, including reserved opcodes.

An RV32I processor does not have an architectural condition-code register; these flags are useful for studying arithmetic and may be used internally by a later datapath.

## 8. RTL design methodology

1. Define the module ports and opcode constants.
2. Create a combinational `always @*` block with complete default assignments.
3. Implement operations using a `case` statement and a default branch.
4. Extend operands to 33 bits for unsigned carry detection.
5. Use explicit signed casting for arithmetic right shift and signed comparisons.
6. Calculate zero, negative, carry and overflow flags consistently.
7. Simulate the module, then synthesize and inspect the inferred hardware.

The design should avoid inferred latches, unintended width truncation, incomplete combinational assignments and ambiguous signedness.

## 9. Functional verification strategy

Functional verification checks whether the actual RTL output matches the expected specification for each stimulus. The testbench will drive both operands and the control input, compute expected outputs and automatically compare the result and all four flags.

### Directed test vectors (expected results)

Flags are shown in the order **Z, C, N, V**. These are specification-derived expectations, not measured simulation results.

| Operation | A (hex) | B (hex) | Result (hex) | Z C N V |
| --- | --- | --- | --- | --- |
| ADD | 0000000F | 00000005 | 00000014 | 0 0 0 0 |
| ADD | FFFFFFFF | 00000001 | 00000000 | 1 1 0 0 |
| ADD | 7FFFFFFF | 00000001 | 80000000 | 0 0 1 1 |
| SUB | 00000005 | 00000005 | 00000000 | 1 1 0 0 |
| SUB | 00000000 | 00000001 | FFFFFFFF | 0 0 1 0 |
| SUB | 80000000 | 00000001 | 7FFFFFFF | 0 1 0 1 |
| AND | F0F0F0F0 | 0F0F0F0F | 00000000 | 1 0 0 0 |
| OR | F0F0F0F0 | 0F0F0F0F | FFFFFFFF | 0 0 1 0 |
| XOR | AAAAAAAA | AAAAAAAA | 00000000 | 1 0 0 0 |
| NOT | 00000000 | 00000000 | FFFFFFFF | 0 0 1 0 |
| SLL | 00000001 | 0000001F | 80000000 | 0 0 1 0 |
| SRL | 80000000 | 0000001F | 00000001 | 0 0 0 0 |
| SRA | 80000000 | 00000001 | C0000000 | 0 0 1 0 |
| SLT | FFFFFFFF | 00000001 | 00000001 | 0 0 0 0 |
| SLTU | FFFFFFFF | 00000001 | 00000000 | 1 0 0 0 |
| EQ | 12345678 | 12345678 | 00000001 | 0 0 0 0 |
| Reserved | FFFFFFFF | FFFFFFFF | 00000000 | 1 0 0 0 |

### Additional verification scenarios

- Exercise all 16 opcode values.
- Cover zero, all-ones, maximum positive and minimum signed operands.
- Test shift amounts 0, 1 and 31; verify that higher bits of B are ignored.
- Compare equal operands, different signs and unsigned boundary values.
- Check arithmetic overflow and carry/no-borrow independently.
- Apply reproducible pseudo-random inputs and check every output.
- Flag unknown outputs or mismatches using case inequality (`!==`) in the testbench.
- Produce an end-of-run pass/fail summary.

## 10. Technology stack and tools

| Tool | Purpose |
| --- | --- |
| Verilog HDL | RTL implementation and testbench |
| AMD Vivado | RTL elaboration, behavioral simulation, synthesis and schematic inspection |
| Icarus Verilog (optional) | Command-line functional simulation |
| GTKWave (optional) | VCD waveform visualization |
| Git and GitHub | Version control and documentation |

No physical FPGA board is required for the initial simulation and synthesis workflow. A supported board can be used later for an optional hardware demonstration.

## 11. Proposed repository structure

```text
32-bit-ALU/
├── rtl/
│   └── alu_32bit.v
├── tb/
│   └── alu_32bit_tb.v
├── docs/
│   ├── architecture.png
│   └── specification.md
├── results/
│   ├── simulation.png
│   ├── test_summary.txt
│   └── synthesis_report.txt
└── README.md
```

The source, documentation and results files shown above are planned deliverables.

## 12. How to simulate and synthesize

### AMD Vivado

After adding the RTL and testbench files:

1. Create a new RTL project in Vivado.
2. Select an appropriate FPGA device or available board.
3. Add `rtl/alu_32bit.v` under Design Sources.
4. Add `tb/alu_32bit_tb.v` under Simulation Sources.
5. Set the ALU module as the design top and its testbench as the simulation top.
6. Run Behavioral Simulation and inspect inputs, opcode, result and flags.
7. Review the testbench pass/fail summary.
8. Run Synthesis and open the synthesized design.
9. Record device-specific utilization and any synthesis warnings.

### Optional command-line simulation

When the proposed source files are implemented, run from the repository root with Icarus Verilog installed:

```bash
mkdir -p build
iverilog -g2005 -s alu_32bit_tb -o build/alu_tb rtl/alu_32bit.v tb/alu_32bit_tb.v
vvp build/alu_tb
```

If the testbench generates a VCD waveform, open that file in GTKWave.

## 13. Results and project evidence

| Deliverable | Status |
| --- | --- |
| Functional specification | Defined in this README |
| RTL source | Pending |
| Self-checking testbench | Pending |
| Behavioral simulation and waveform | Pending |
| Verified test summary | Pending |
| Synthesized RTL schematic | Pending |
| FPGA resource utilization | Pending |
| Timing analysis | Pending |

Record the device, tool version, constraints and actual results when available. Do not infer maximum clock frequency from an unconstrained combinational ALU. Use realistic input/output delays or a registered wrapper for meaningful timing measurements.

## 14. Skills demonstrated upon completion

- Digital logic and synthesizable Verilog HDL
- Arithmetic datapath and control logic design
- Signed and unsigned operations
- Functional verification and corner-case analysis
- Simulation, waveform debugging and testbench development
- RTL synthesis and hardware utilization analysis
- Technical documentation and version control

## 15. Future enhancements

- Parameterized operand width.
- Alternative adder architectures with timing and area comparison.
- RV32I-compatible ALU control interface.
- SystemVerilog assertions and functional coverage.
- Formal equivalence checking against a behavioral reference model.
- Integration into a single-cycle and subsequently a pipelined RISC-V CPU.

## 16. References for further study

- AMD Vivado documentation: https://docs.amd.com/
- RISC-V specifications: https://riscv.org/specifications/
- Icarus Verilog documentation: https://steveicarus.github.io/iverilog/

---

## Author

**Rohit Shankar**  
B.Tech — Electronics and Communication Engineering  
Deenbandhu Chhotu Ram University of Science and Technology, Murthal

**Interests:** Silicon Hardware Engineering, Frontend VLSI, RTL Design, ASIC Design and Verification, SoC Architecture

[LinkedIn](https://www.linkedin.com/in/rohit-shankar-17a50b290/) · [Email](mailto:rohitshankar.official@gmail.com)
