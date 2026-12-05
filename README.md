# RISC-V RV32IM CPU Cores & MCU in Structural VHDL

Final project of the **Advanced CPU Architecture and Hardware Accelerators Lab (361-1-4693)**, Ben-Gurion University of the Negev, 2026.

**Authors:** Yuval Elron & Amit Postelnik

The repository holds two related designs, both written in structural VHDL, simulated in ModelSim, synthesized in Quartus and validated on a **DE10-Standard** board (Cyclone V `5CSXFC6D6F31C6`) with Signal-Tap:

1. **RV32IM CPU core.** A single-cycle baseline and a **5-stage pipelined** version built from it (Lab 5).
2. **RV32IM single-cycle MCU.** The single-cycle core extended into a microcontroller with memory-mapped GPIO, a basic timer with PWM and capture, a vectored interrupt controller, and a hardware division accelerator in its own clock domain.

---

## 1. Pipelined RV32IM core (`risc v cpu - project/`)

Converts the supplied single-cycle RV32IM core into a five-stage pipeline: **IF → ID → EX → MEM → WB**.

![5-stage pipeline diagram](project_cpu/docs/pipeline_diagram.svg)

| Block | What it does |
|---|---|
| `forwarding_unit.vhd` | Bypasses EX/MEM and MEM/WB results into EX, so back-to-back dependencies don't stall |
| `STALL_UNIT.vhd` | Detects load-use and MUL-use hazards and inserts a one-cycle bubble |
| `FLUSH_UNIT.vhd` | Squashes wrong-path instructions when a branch, JAL or JALR is taken (resolved in MEM) |
| `MUL_STAGE1/2.VHD` | Two-stage multiplier from four 8×8 partial products, split across EX and MEM |
| `IF_ID` / `ID_EX` / `ex_mem` / `MEM_WB` regs | Pipeline registers with stall (hold/bubble) and flush support |
| `PLL.vhd` | 50 MHz board clock → 75 MHz core clock (bypassed in simulation) |
| Debug layer | Per-stage PC and instruction taps through a shadow pipeline, plus clock, stall and flush counters and a breakpoint trigger for Signal-Tap |

Full per-file description: [`risc v cpu - project/DOC/Readme.txt.md`](risc%20v%20cpu%20-%20project/DOC/Readme.txt.md) · Report: [`Report_lab5.pdf`](risc%20v%20cpu%20-%20project/DOC/Report_lab5.pdf)

---

## 2. RV32IM single-cycle MCU (`mcu - project/`)

The single-cycle core connected to on-chip memory and peripherals over a shared byte-wide bidirectional data bus, with the I/O region starting at `0x2000`.

![MCU system block diagram](project_cpu/docs/mcu_block_diagram.svg)

**Peripherals**

- **GPIO.** LEDs and six 7-segment displays (latched outputs), switches (input).
- **Pushbuttons.** KEY1 to KEY3, each producing an interrupt request.
- **Basic Timer.** Configurable clock source and divider, two compare registers driving a PWM output, and a capture unit.
- **Interrupt controller.** `IE`, `IFG` and `TYPE` registers with a fixed-priority encoder. Vectors: Reset `0x00`, Basic Timer `0x10`, KEY1 `0x14`, KEY2 `0x18`, KEY3 `0x1C`.
- **Division accelerator.** Restoring divider in its own fast clock domain, with a two-flip-flop operand synchronizer and a handshake to the core.

**Memory map (I/O)**

| Address | Register |
|---|---|
| `0x2000` | `PORT_LEDR` |
| `0x2004` / `0x2005` | `PORT_HEX0` / `PORT_HEX1` |
| `0x2008` / `0x2009` | `PORT_HEX2` / `PORT_HEX3` |
| `0x200C` / `0x200D` | `PORT_HEX4` / `PORT_HEX5` |
| `0x2010` | `PORT_SW` |
| `0x2014` | `PORT_PB` |
| `0x202C` / `0x202D` / `0x202E` | `IE` / `IFG` / `TYPE` |

Full per-file description and build instructions: [`mcu - project/DOC/Readme.txt`](mcu%20-%20project/DOC/Readme.txt) · Report: [`Final_report.pdf`](mcu%20-%20project/DOC/Final_report.pdf)

---

## Repository structure

```
.
├── risc v cpu - project/          Lab 5: CPU cores
│   ├── DUT/RV32IM_sc/             single-cycle core sources
│   ├── DUT/RV32IM_pipline/        5-stage pipelined core sources
│   ├── TB/                        testbenches (sc + pipeline)
│   ├── SIM/                       ModelSim waveform macros
│   ├── Quartus/                   SDC, Signal-Tap and SOF per core
│   ├── DOC/                       readme + lab report
│   └── RTLAB5.mem                 data-memory dump
│
├── mcu - project/                 Final project: MCU
    ├── DUT/RV32IMscMCU/           32 synthesizable VHDL files
    ├── TB/RV32IMscMCU/            tb_mcu_top.vhd
    ├── SIM/RV32IMscMCU/           ModelSim waveform macro
    ├── Quartus/RV32IMscMCU/       SDC, Signal-Tap and SOF
    └── DOC/                       readme + final report
│
└── docs/                          block diagrams (SVG)
```

---

## Running it

**Simulation (ModelSim – Intel FPGA Edition)**

1. Compile everything with VHDL-2008 (`vcom -2008`). The design uses `altsyncram`, so the `altera_mf` library must be available.
2. Set `G_MODELSIM = 1` in `cond_compilation_package.vhd` so the clocks come straight from the testbench.
3. Point the `init_file` attributes in `IFETCH.VHD` (ITCM) and `DMEMORY.VHD` (DTCM) at the `ITCM.hex` / `DTCM.hex` of the program to run.
4. Start the testbench and load the `.do` macro from `SIM/` for the grouped waveform view.

**FPGA (Quartus Prime, DE10-Standard)**

1. Add all files from the relevant `DUT/` folder and set VHDL input to 2008.
2. Top entity: `mcu_system` (MCU) or `PIPLINE_USER_INTERFACE` (pipelined core).
3. Set `G_MODELSIM = 0` so the PLLs are instantiated, and add the `.sdc` file.
4. Compile, program the board with the `.sof`, and open the `.stp` file in Signal-Tap.

---

## Tools

Intel Quartus Prime · ModelSim · TimeQuest · Signal-Tap II · RARS (golden reference for verification)
