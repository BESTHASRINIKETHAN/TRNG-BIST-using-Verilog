# 🔐 True Random Number Generator (TRNG) using MSFRO with BIST

![Verilog](https://img.shields.io/badge/Language-Verilog-blue)
![Vivado](https://img.shields.io/badge/Tool-Xilinx%20Vivado-red)
![FPGA](https://img.shields.io/badge/Platform-FPGA-success)
![ASIC](https://img.shields.io/badge/Domain-VLSI-orange)
![DFT](https://img.shields.io/badge/DFT-BIST-important)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Project Overview

This project implements a **True Random Number Generator (TRNG)** using a **Multi-Stage Feedback Ring Oscillator (MSFRO)**. Randomness is generated from clock jitter and processed through XOR logic and D Flip-Flop sampling. A **Built-In Self-Test (BIST)** architecture verifies the functionality of the design.

The complete design is written in **Verilog HDL**, simulated using **Xilinx Vivado**, and organized as a modular RTL project.

---

# 🏗️ Block Diagram

> Save your block diagram as:

```
Documentation/Block_Diagram.png
```

Then GitHub will automatically display it.

```markdown
<p align="center">
<img src="Documentation/Block_Diagram.png" width="850">
</p>
```

---

# 🏛️ Architecture

```
MSFRO-1
          \
           XOR ----> D Flip-Flop ----> Entropy Collector ----> Random Output
          /
MSFRO-2

                     │
                     ▼

         +-------------------------+
         |       BIST System       |
         |-------------------------|
         | LFSR                    |
         | Test Pattern Generator  |
         | MISR                    |
         | Scan Chain              |
         | BIST Controller         |
         +-------------------------+
```

---

# 🚀 Features

- Hardware True Random Number Generator
- Multi-Stage Feedback Ring Oscillator (MSFRO)
- XOR-based Randomness Enhancement
- D Flip-Flop Sampling
- Entropy Collection
- Linear Feedback Shift Register (LFSR)
- Multiple Input Signature Register (MISR)
- Scan Chain
- Built-In Self-Test (BIST)
- Modular Verilog Design

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Verilog HDL | RTL Design |
| Xilinx Vivado | Simulation & Synthesis |
| ModelSim | Functional Verification |
| Cadence Genus | ASIC Synthesis |

---

# 📂 Repository Structure

```
TRNG-BIST-MSFRO
│
├── README.md
├── RTL
├── Testbench
├── Constraints
├── Simulation
├── Synthesis
├── Documentation
└── Images
```

---

# 📁 RTL Modules

| Module | Description |
|---------|-------------|
| trng_top | Top Module |
| msfro | Random Oscillator |
| msfro2 | Second Oscillator |
| xor_random | XOR Random Generator |
| dff_sampler | Sampling Circuit |
| entropy_collector | Entropy Collection |
| lfsr | Pattern Generator |
| misr | Signature Register |
| scan_chain | Scan Logic |
| test_pattern | Test Pattern Generator |
| bist_controller | Self-Test Controller |
| pll_clock | Clock Generator |

---

# ▶️ Simulation

Save your waveform as

```
Simulation/waveform.png
```

Display it using

```markdown
<p align="center">
<img src="Simulation/waveform.png" width="900">
</p>
```

---

# 🔧 RTL Schematic

Save the synthesis schematic as

```
Synthesis/rtl_schematic.png
```

Display it using

```markdown
<p align="center">
<img src="Synthesis/rtl_schematic.png" width="900">
</p>
```

---

# 📊 Results

✔ Random bit generation verified

✔ Functional simulation successful

✔ BIST executed successfully

✔ Scan Chain operational

✔ MISR generated output signature

✔ RTL synthesized successfully

---

# 💡 Applications

- Hardware Security
- Cryptography
- Secure Communication
- FPGA Security
- Random Key Generation
- ASIC Testing

---

# 🔮 Future Improvements

- NIST Randomness Test Suite
- ATPG Integration
- ASIC Physical Design Flow
- UVM Verification
- Low-Power Optimization

---

# 👨‍💻 Author

**Srinikethan**

M.Tech – VLSI Design

Interested in

- RTL Design
- DFT
- ASIC Design
- Verification

---

# 📜 License

This project is licensed under the MIT License.
