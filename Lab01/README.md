# Lab01: Introduction to FPGA and Digital Design

> *Note: Update the title above to match the exact experiment title provided by your instructor.*

---

## 1. Objectives

- [List the main learning and design objectives of Lab01.]
- [Objective 2]
- [Objective 3]

---

## 2. Design Specifications

- **Inputs:** `[List input ports, bit-widths, and descriptions]`
- **Outputs:** `[List output ports, bit-widths, and descriptions]`
- **Functional Requirements:** `[Describe truth table, state behavior, timing, or target FPGA board constraints]`
- **Target Tools / Hardware:** `[e.g., Vivado / Quartus / ModelSim / Icarus Verilog, FPGA Board Model]`

---

## 3. Design Methodology

- [Explain the architectural approach: block diagram, Boolean equations, RTL design style (structural/behavioral/dataflow), FSM state diagram, etc.]
- [Describe how the design was modularized.]

---

## 4. Source Code Description

Place all actual Verilog/VHDL source files in [`src/`](./src/) and testbench files in [`testbench/`](./testbench/).

| File | Directory | Description |
| :--- | :--- | :--- |
| `[top_module.v / .vhd]` | `src/` | `[Brief description of the main design module]` |
| `[tb_top_module.v / .vhd]` | `testbench/` | `[Brief description of the testbench and test cases]` |

---

## 5. Simulation Procedure

1. [Describe the simulator used (e.g., Vivado Simulator, ModelSim, Icarus Verilog + GTKWave).]
2. [Explain how the testbench stimulates the design and what test vectors/edge cases are checked.]
3. [Include commands or steps used to compile and run the simulation.]

---

## 6. Simulation Results

Store waveform files and simulation logs in [`simulation/`](./simulation/) and screenshots in [`evidence/`](./evidence/).

- [Summarize whether the simulated outputs matched expected results across all test cases.]
- [Reference or embed waveform screenshots, e.g.: `![Simulation Waveform](./evidence/simulation_waveform.png)`]

---

## 7. Hardware Implementation Results (If Applicable)

Store FPGA pin assignments, synthesis/compilation screenshots, programming proof, and hardware testing photos in [`evidence/`](./evidence/).

- **Pin Assignments:** `[Describe or attach pin constraint file / screenshot]`
- **Synthesis & Compilation Summary:** `[Resource utilization: LUTs, FFs, timing summary]`
- **FPGA Programming & Hardware Testing:** `[Describe on-board verification results and link photos/screenshots]`

*(If this experiment is simulation-only, state "Not applicable — simulation-only experiment.")*

---

## 8. Problems Encountered and Solutions

| Problem | Root Cause | Solution |
| :--- | :--- | :--- |
| `[e.g., Synthesis latch warning / timing mismatch]` | `[Cause]` | `[How it was resolved]` |

---

## 9. Conclusion

- [Summarize key outcomes, what was verified successfully, and lessons learned from Lab01.]

---

## Checklist Before Final Commit

- [ ] Verilog/VHDL source files uploaded to `src/`
- [ ] Testbench files uploaded to `testbench/` (if applicable)
- [ ] Simulation waveforms and logs uploaded to `simulation/`
- [ ] Screenshots / FPGA implementation evidence uploaded to `evidence/`
- [ ] Final lab report (PDF) uploaded to `report/`
- [ ] This `README.md` completed and main repository `README.md` status updated
