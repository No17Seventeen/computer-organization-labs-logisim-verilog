# 计算机组成实验作品集：Logisim 与 Verilog

这是一个计算机组成与结构课程实验报告作品集，内容覆盖数字逻辑部件、存储器系统、MIPS CPU 设计和处理器级安全扩展。

这些报告来自计算机组成课程实验，已去除个人敏感信息。当前仓库只保留整理后的实验报告，不包含完整源码、原始课程材料或构建产物。

## 内容结构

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

## 实验概览

| 报告 | 内容 |
| --- | --- |
| `lab01-alu-design-report.pdf` | 运算器与算术电路设计，包括快速加法器及相关数据通路部件 |
| `lab02-basic-components-report.pdf` | CPU 基本功能部件设计，包括寄存器堆等可复用硬件模块 |
| `lab03-memory-system-report.pdf` | 存储器系统设计，包括 RAM 组织、读写控制、数据对齐和访问宽度处理 |
| `lab04-mips-cpu-logisim-report.pdf` | 基于 Logisim 风格电路搭建的 MIPS CPU 数据通路与控制逻辑设计 |
| `lab05-single-cycle-mips-cpu-verilog-report.pdf` | 基于 Verilog HDL 的单周期 MIPS CPU 实现，覆盖取指、译码、执行、访存、写回和 PC 更新 |
| `lab06-security-extension-report.pdf` | 处理器级安全扩展，包括缓冲区溢出分析，以及 NX、影子栈、粗粒度 CFI 等硬件防御机制 |

## 覆盖主题

- 数字逻辑与算术电路
- 寄存器堆和 CPU 基本部件
- 存储器模块与访存控制
- MIPS 指令译码与控制信号生成
- 单周期 CPU 数据通路设计
- Verilog HDL 实现与 testbench 验证
- 处理器级安全机制
- 控制流完整性与体系结构防御思想

## 工具与环境

实验涉及：

- Logisim 风格数字电路设计
- Verilog HDL
- 本地 testbench 验证
- MIPS CPU 数据通路与指令级行为分析
- 部分实验使用 VSCode / WSL 风格开发流程

## 说明

- 报告在公开前已去除个人信息。
- 仓库不包含原始课程讲义、考试材料、源码压缩包或临时构建产物。
- 安全扩展报告作为受控课程实验的学习记录保留，重点是理解漏洞机制与硬件防御思想，不应被视为生产安全指南或攻击工具。
- 该仓库用于展示本科阶段在计算机组成、数字逻辑、CPU 设计和体系结构安全方面的学习与工程实践，不是生产级硬件设计项目。

