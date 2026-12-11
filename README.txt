ECEN 626 - Final Project
QICK Signal Generator - README / Design Handoff
============================================================

1. Design Overview
For this project, I used the QICK Signal Generator v6 (signal_gen)
RTL in LibreLane with the SKY130A PDK. The submitted design uses
GEN_DDS = "FALSE", N_DDS = 2, and a 20 ns clock period.

Original RTL source:
https://github.com/openquantumhardware/qick/tree/main/firmware/ip/axis_signal_gen_v6/src

2. Tools Used
- LibreLane 3.0.4 / Yosys: RTL synthesis
- OpenROAD: Floorplanning, placement, and routing
- Magic, KLayout, and Netgen: Physical verification
- SKY130A / sky130_fd_sc_hd: Process and standard-cell library
- Icarus Verilog: RTL simulation
- GTKWave: Waveform inspection

3. Included Files
- signal_gen.v - Modified RTL with GEN_DDS = "FALSE"
- ctrl_sg_v6.sv - Supporting control module
- latency_reg.v - Supporting latency module
- config.json - Baseline LibreLane configuration
- config_60.json - 60% floorplan configuration
- results/baseline_50/ - DEF, ODB, SDC, metrics, and logs
- results/denser_60/ - DEF, ODB, SDC, metrics, and logs
- reports/Final_Project_Report.pdf - Final technical report

4. Commands and Reproduction
With LibreLane 3.0.4 and SKY130A installed, run the following
commands from the folder containing the RTL and configuration files:

librelane --to Yosys.Synthesis config.json
librelane --to OpenROAD.IOPlacement config.json
librelane --to OpenROAD.IOPlacement config_60.json

The commands above reproduce the synthesis/floorplan stages for
the provided configurations; they do not reproduce the completed
standalone GDSII run. The full RTL-to-GDSII implementation was
performed earlier in a separate LibreLane run.

5. Recorded Results
- Baseline run RUN_2026-11-19_15-06-51: 50% utilization target,
  135,636 um^2 core area, 369.38 x 367.20 um core dimensions.
- Denser run RUN_2026-11-21_03-30-56: 60% utilization target,
  113,724 um^2 core area, 337.18 x 337.28 um core dimensions.
- The floorplan core-area reduction was approximately 16.16%.
- Earlier completed RTL-to-GDSII run RUN_2026-11-13_20-01-06:
  final GDSII generated, routed wirelength 141,877 um, zero
  reported routing/Magic/KLayout DRC errors, and zero LVS errors.
- Final summary showed positive setup and hold slack but also
  1,310 maximum slew violations and one capacitance violation.
- Basic RTL simulation: 92 expected samples matched in 92 valid
  output cycles. The test was not exhaustive.

The floorplan experiment and completed GDSII implementation are
separate runs. The design is not claimed to be tapeout-ready.

6. Proposed Caravel Interface
Caravel integration was not required after an instructor update.
The technical report describes proposed clock/reset, Wishbone,
memory-adapter, and logic-analyzer/GPIO connections. No Caravel
wrapper was implemented or verified.

7. Missing Artifacts and Tool Availability
The RTL testbench (signal_gen_tb.sv), the completed November 13
GDSII file, and the associated full-flow reports are not included
in this repository. They were previously used/generated in nanoHUB,
and were unavailable when these submission files were assembled.
nanoHUB posted a service notice that EDA tools might be unavailable due to cooling
problems at its Math datacenter. The final technical report
contains previously captured simulation and GDSII screenshots,
measurements, and verification results. These screenshots do not
replace the missing source files or implementation artifacts.

8. Git Revision
Project files commit:
fa2bab061de96fe3eafa109a8076081e36de84e5
