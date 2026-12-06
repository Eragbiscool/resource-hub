# Digital VLSI Physical Design

## Learning Roadmap — RTL to GDSII

**Selected Domain:** Digital VLSI

**Specialization:** ASIC Physical Design (Back-end Implementation)

**Objective:** Develop the knowledge and practical skills needed to convert a synthesized digital netlist into a timing-closed, physically verified layout while optimizing power, performance and area (PPA).

---

## Complete Learning Flow

1. Digital Electronics Fundamentals
2. CMOS and MOSFET Fundamentals
3. Verilog and RTL Basics
4. Linux and Tcl Scripting
5. Logic Synthesis
6. Static Timing Analysis Fundamentals
7. Floorplanning and Power Planning
8. Placement and Optimization
9. Clock Tree Synthesis (CTS)
10. Routing
11. Timing Closure and ECO
12. Physical Verification (DRC & LVS)
13. Signoff and GDSII

**Scope:** The 13 main steps follow the supplied screenshots. The subtopics and exercises are proposed learning guidance. In real projects, timing and verification are iterative, and the core physical design work usually begins with the synthesized netlist.

---

# Detailed Learning Flow

## 01. Digital Electronics Fundamentals

Understand the logic and sequential elements that will be physically implemented.

### Learning Sequence

- Binary and hexadecimal
- Boolean algebra
- Logic gates and truth tables
- Combinational circuits (MUX, decoder, adder)
- Latches and flip-flops
- Registers and counters
- FSM
- Clocks, reset and propagation delay

### Practical Exercise

Design a 4-bit counter and draw its timing diagram; identify launch and capture flip-flops.

---

## 02. CMOS and MOSFET Fundamentals

Understand why cells consume power and why physical interconnect affects timing.

### Learning Sequence

- Semiconductor basics
- NMOS and PMOS
- Operating regions
- CMOS inverter and NAND/NOR
- Fabrication layers, contacts and vias
- Capacitance and resistance
- Dynamic/leakage power
- PVT and threshold voltage

### Practical Exercise

Draw a CMOS inverter and explain how load capacitance changes delay; compare high- and low-Vt cells.

---

## 03. Verilog and RTL Basics

Read the logical description of a digital block and understand its hardware mapping.

### Learning Sequence

- Modules and ports
- Wire and reg/logic
- Continuous assignments
- Combinational always blocks
- Sequential always blocks
- Blocking/nonblocking assignments
- Synthesizable RTL
- Basic testbench and waveform analysis

### Practical Exercise

Write and simulate a counter or ALU using Icarus Verilog and GTKWave.

---

## 04. Linux and Tcl Scripting

Operate EDA tools and automate repeatable tasks.

### Learning Sequence

- Linux navigation and permissions
- grep, find, sed and awk
- Shell commands and pipes
- Tcl variables, lists and expressions
- Loops and procedures
- File I/O
- EDA commands and collections
- Report automation

### Practical Exercise

Write a Tcl script that reads a report, filters violations and saves a summary.

---

## 05. Logic Synthesis

Understand how RTL becomes a standard-cell gate-level netlist.

### Learning Sequence

- Standard-cell types and drive strengths
- Liberty timing/power models
- RTL elaboration
- SDC constraints
- Technology mapping
- Timing/area/power optimization
- Scan/DFT fundamentals
- Netlist and report review
- Logical equivalence checking

### Practical Exercise

Synthesize a counter with Yosys or an available commercial tool; inspect mapped cells and area.

---

## 06. Static Timing Analysis Fundamentals

Analyze whether data arrives within timing requirements without simulation vectors.

### Learning Sequence

- Timing paths
- Clock-to-Q and cell/net delay
- Setup and hold
- Arrival/required time and slack
- Clock skew, latency and uncertainty
- SDC clocks and I/O delays
- Timing exceptions
- PVT, OCV and MMMC
- WNS/TNS

### Practical Exercise

Calculate setup and hold slack by hand; run OpenSTA and trace a critical path.

---

## 07. Floorplanning and Power Planning

Prepare the physical boundaries, macros, rows and power delivery before placement.

### Learning Sequence

- Import netlist, LEF, Liberty, SDC and power intent
- Link libraries and set MMMC/RC corners
- Die/core size and utilization
- Macro and pin placement
- Halos, blockages and channels
- Rows and tap/endcap cells
- Power rings, straps, rails and vias
- IR drop and EM basics

### Practical Exercise

Build two floorplans for the same block; compare utilization and congestion, then generate a connected power grid.

---

## 08. Placement and Optimization

Locate standard cells legally while optimizing power, performance and area (PPA).

### Learning Sequence

- Standard-cell sites and rows
- Global placement
- Legalization and detailed placement
- Timing/congestion-driven optimization
- Buffering and sizing
- High-fanout nets
- Transition/capacitance checks
- Spare-cell planning
- Pre-CTS timing review

### Practical Exercise

Place a small block; inspect density and congestion; compare timing before and after optimization.

---

## 09. Clock Tree Synthesis (CTS)

Build the clock distribution network to sequential cells with controlled skew, latency and slew.

### Learning Sequence

- Clock sources and sinks
- Ideal vs propagated clocks
- Skew, latency, jitter and slew
- Clock buffers/inverters
- Clock constraints and sink grouping
- Tree construction and balancing
- NDR and shielding
- Post-CTS setup/hold analysis
- Clock optimization

### Practical Exercise

Run CTS and compare skew, insertion delay, clock buffer count and timing before/after CTS.

---

## 10. Routing

Create the actual metal and via connections between placed cells.

### Learning Sequence

- Metal stack and routing tracks
- Global routing
- Track assignment
- Detailed routing
- Via selection
- Width/spacing rules
- Congestion and antenna fixes
- Crosstalk/shielding
- Post-route DRC
- Parasitic extraction (SPEF)

### Practical Exercise

Route the block; locate a congested region or routing violation and fix it; extract RC parasitics.

---

## 11. Timing Closure and ECO

Fix remaining timing and electrical violations without unnecessarily rebuilding the design.

### Learning Sequence

- Post-route STA with SPEF
- Identify WNS/TNS and critical paths
- Setup/hold root-cause analysis
- Cell sizing, Vt swaps and buffering
- Placement/routing changes
- Timing and functional ECO
- Spare cells and metal-only ECO
- Equivalence and repeated timing checks

### Practical Exercise

Fix one setup and one hold violation; compare reports and confirm the fixes do not introduce other violations.

---

## 12. Physical Verification (DRC & LVS)

Verify that the layout obeys fabrication rules and matches the intended circuit connectivity.

### Learning Sequence

- Foundry rule decks
- DRC width, spacing and enclosure
- LVS extraction and netlist comparison
- Shorts/opens diagnosis
- Antenna and density checks
- ERC basics
- Fix violations
- Rerun verification

### Practical Exercise

Run DRC and LVS on a small layout, investigate an error and demonstrate a clean rerun.

---

## 13. Signoff and GDSII

Validate the final implementation and prepare manufacturing data.

### Learning Sequence

- Signoff STA across MMMC
- Signal integrity and crosstalk
- Power analysis
- Static/dynamic IR drop and EM
- Metal fill and re-extraction
- Final DRC/LVS and equivalence
- GDSII/OASIS export
- Tape-out checklist

### Practical Exercise

Generate final timing, power and verification reports; export GDSII and inspect it in KLayout.

---
