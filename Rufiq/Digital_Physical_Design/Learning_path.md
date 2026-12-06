Complete learning flow
01  Digital Electronics Fundamentals
02  CMOS and MOSFET Fundamentals
03  Verilog and RTL Basics
04  Linux and Tcl Scripting
05  Logic Synthesis
06  Static Timing Analysis Fundamentals
07  Floorplanning and Power Planning
08  Placement and Optimization
09  Clock Tree Synthesis (CTS)
10  Routing
11  Timing Closure and ECO
12  Physical Verification (DRC & LVS)
13  Signoff and GDSII

Detailed learning flow
01  Digital Electronics Fundamentals
Understand the logic and sequential elements that will be physically implemented.

Learning sequence
Binary and hexadecimal → Boolean algebra → logic gates and truth tables → combinational circuits (MUX, decoder, adder) → latches and flip-flops → registers and counters → FSM → clocks, reset and propagation delay.

Practical exercise
Design a 4-bit counter and draw its timing diagram; identify launch and capture flip-flops.

02  CMOS and MOSFET Fundamentals
Understand why cells consume power and why physical interconnect affects timing.

Learning sequence
Semiconductor basics → NMOS and PMOS → operating regions → CMOS inverter and NAND/NOR → fabrication layers, contacts and vias → capacitance and resistance → dynamic/leakage power → PVT and threshold voltage.

Practical exercise
Draw a CMOS inverter and explain how load capacitance changes delay; compare high- and low-Vt cells.



Detailed learning flow
03  Verilog and RTL Basics
Read the logical description of a digital block and understand its hardware mapping.

Learning sequence
Modules and ports → wire and reg/logic → continuous assignments → combinational always blocks → sequential always blocks → blocking/nonblocking assignments → synthesizable RTL → basic testbench and waveform analysis.

Practical exercise
Write and simulate a counter or ALU using Icarus Verilog and GTKWave.

04  Linux and Tcl Scripting
Operate EDA tools and automate repeatable tasks.

Learning sequence
Linux navigation and permissions → grep, find, sed and awk → shell commands and pipes → Tcl variables, lists and expressions → loops and procedures → file I/O → EDA commands and collections → report automation.

Practical exercise
Write a Tcl script that reads a report, filters violations and saves a summary.



Detailed learning flow
05  Logic Synthesis
Understand how RTL becomes a standard-cell gate-level netlist.

Learning sequence
Standard-cell types and drive strengths → Liberty timing/power models → RTL elaboration → SDC constraints → technology mapping → timing/area/power optimization → scan/DFT fundamentals → netlist and report review → logical equivalence checking.

Practical exercise
Synthesize a counter with Yosys or an available commercial tool; inspect mapped cells and area.

06  Static Timing Analysis Fundamentals
Analyze whether data arrives within timing requirements without simulation vectors.

Learning sequence
Timing paths → clock-to-Q and cell/net delay → setup and hold → arrival/required time and slack → clock skew, latency and uncertainty → SDC clocks and I/O delays → timing exceptions → PVT, OCV and MMMC → WNS/TNS.

Practical exercise
Calculate setup and hold slack by hand; run OpenSTA and trace a critical path.



Detailed learning flow
07  Floorplanning and Power Planning
Prepare the physical boundaries, macros, rows and power delivery before placement.

Learning sequence
Import netlist, LEF, Liberty, SDC and power intent → link libraries and set MMMC/RC corners → die/core size and utilization → macro and pin placement → halos, blockages and channels → rows and tap/endcap cells → power rings, straps, rails and vias → IR drop and EM basics.

Practical exercise
Build two floorplans for the same block; compare utilization and congestion, then generate a connected power grid.

08  Placement and Optimization
Locate standard cells legally while optimizing power, performance and area (PPA).

Learning sequence
Standard-cell sites and rows → global placement → legalization and detailed placement → timing/congestion-driven optimization → buffering and sizing → high-fanout nets → transition/capacitance checks → spare-cell planning → pre-CTS timing review.

Practical exercise
Place a small block; inspect density and congestion; compare timing before and after optimization.



Detailed learning flow
09  Clock Tree Synthesis (CTS)
Build the clock distribution network to sequential cells with controlled skew, latency and slew.

Learning sequence
Clock sources and sinks → ideal vs propagated clocks → skew, latency, jitter and slew → clock buffers/inverters → clock constraints and sink grouping → tree construction and balancing → NDR and shielding → post-CTS setup/hold analysis → clock optimization.

Practical exercise
Run CTS and compare skew, insertion delay, clock buffer count and timing before/after CTS.

10  Routing
Create the actual metal and via connections between placed cells.

Learning sequence
Metal stack and routing tracks → global routing → track assignment → detailed routing → via selection → width/spacing rules → congestion and antenna fixes → crosstalk/shielding → post-route DRC → parasitic extraction (SPEF).

Practical exercise
Route the block; locate a congested region or routing violation and fix it; extract RC parasitics.



Detailed learning flow
11  Timing Closure and ECO
Fix remaining timing and electrical violations without unnecessarily rebuilding the design.

Learning sequence
Post-route STA with SPEF → identify WNS/TNS and critical paths → setup/hold root-cause analysis → cell sizing, Vt swaps and buffering → placement/routing changes → timing and functional ECO → spare cells and metal-only ECO → equivalence and repeated timing checks.

Practical exercised confirm the fixes do not introduce other violations.

12  Physical Verification (DRC & LVS)
Verify that the layout obeys fabrication rules and matches the intended circuit connectivity.

Learning sequence
Foundry rule decks → DRC width, spacing and enclosure → LVS extraction and netlist comparison → shorts/opens diagnosis → antenna and density checks → ERC basics → fix violations → rerun verification.

Practical exercise
Run DRC and LVS on a small layout, investigate an error and demonstrate a clean rerun.



Detailed learning flow
13  Signoff and GDSII
Validate the final implementation and prepare manufacturing data.

Learning sequence
Signoff STA across MMMC → signal integrity and crosstalk → power analysis → static/dynamic IR drop and EM → metal fill and re-extraction → final DRC/LVS and equivalence → GDSII/OASIS export → tape-out checklist.

Practical exercise
Generate final timing, power and verification reports; export GDSII and inspect it in KLayout.

