# Computer Organization Labs: Logisim & Verilog

[中文说明](./README_CN.md)

A portfolio of computer organization and architecture lab reports, focusing on digital logic components, memory systems, MIPS CPU design, and processor-level security extensions.

The reports in this repository were prepared as part of a computer organization course. They are included as anonymized design and implementation records. This repository currently contains reports only, not the full source code or original course materials.

## Contents

```text
.
├── README.md
├── README_CN.md
└── reports/
    ├── lab01-alu-design-report.pdf
    ├── lab02-basic-components-report.pdf
    ├── lab03-memory-system-report.pdf
    ├── lab04-mips-cpu-logisim-report.pdf
    ├── lab05-single-cycle-mips-cpu-verilog-report.pdf
    └── lab06-security-extension-report.pdf
```

## Lab Overview

| Report | Topic |
| --- | --- |
| `lab01-alu-design-report.pdf` | ALU and arithmetic circuit design, including fast adder construction and related datapath components |
| `lab02-basic-components-report.pdf` | Basic CPU components, including register file and other reusable hardware modules |
| `lab03-memory-system-report.pdf` | Memory system design, including RAM organization, read/write control, data alignment, and access-width handling |
| `lab04-mips-cpu-logisim-report.pdf` | MIPS CPU datapath and control design using Logisim-style circuit construction |
| `lab05-single-cycle-mips-cpu-verilog-report.pdf` | Single-cycle MIPS CPU implementation with Verilog HDL, covering instruction fetch, decode, execution, memory access, writeback, and PC update |
| `lab06-security-extension-report.pdf` | Processor-level security extensions, including buffer-overflow analysis and hardware defenses such as NX, shadow stack, and coarse-grained CFI |

## Topics Covered

- Digital logic and arithmetic circuits
- Register files and basic CPU components
- Memory modules and access-control logic
- MIPS instruction decoding and control-signal generation
- Single-cycle CPU datapath design
- Verilog HDL implementation and testbench-based verification
- Processor-level security mechanisms
- Control-flow integrity and defensive architecture ideas

## Tools and Environment

The reports involve experiments with:

- Logisim-style digital circuit design
- Verilog HDL
- Local testbench verification
- MIPS CPU datapath and instruction-level behavior
- VSCode / WSL-style development workflow for some experiments

## Notes

- Personal information has been removed from the reports before publication.
- Original course handouts, exam materials, source packages, and temporary build artifacts are not included.
- The security-extension report is kept as an educational record of a controlled course lab. It should be read as a study of vulnerability mechanisms and hardware defenses, not as a production security guide or exploit toolkit.
- This repository is intended to show undergraduate learning and engineering practice in computer organization, not production-grade hardware design.

