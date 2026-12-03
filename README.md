# Ireland 3-Node Stochastic Power System & Capacity Expansion Dashboard

[![Explore Interactive Dashboard](https://img.shields.io/badge/📊_Explore_Interactive_Dashboard-Click_Here-blue?style=for-the-badge)](./index.html)

A two-stage stochastic capacity expansion, storage sizing, and economic dispatch modeling case study and interactive dashboard for a 3-node Irish power system (**West_NW_Wind**, **Midlands_Storage**, **Dublin_East**), built with **SpineOpt v1.2.0** (entity-flow schema) and **HiGHS**.

## Overview

Power system planners evaluating future grids must balance upfront capacity and storage investments against transmission bottlenecks, multi-day renewable droughts, and high-wind curtailment risks.

This case study models a 168-hour winter week (**7–14 January 2030**) across a 3-node representation of Ireland coupled to **France_Grid** via the **Celtic_Interconnector** and **Gas_Fuel**. It demonstrates:

- **Programmatic Spine DB Creation:** Builds and populates input and output SQLite databases (`ireland_3node_input.sqlite` and `ireland_3node_output.sqlite`) using `SpineOpt.template()` and `SpineInterface.import_data()` with automatic class-scoped schema detection for SpineOpt v1.x (entity-flow) and backward compatibility with v0.8–v0.10.
- **Two-Stage Stochastic Weather Tree:** Captures a Stage-1 Day-1 root period (`Stage1_Root`, first 24 hours) branching into three Stage-2 weather realizations (`Days 2–7`):
  - `Normal_Winter` (weight `0.50`)
  - `Severe_Dunkelflaute` (weight `0.25`, 4-day wind/PV lull from hour 24 to 120 and +10% peak Dublin demand)
  - `High_Wind_Curtailment` (weight `0.25`, high wind availability during hours 24–120)[cite: 1, 2]
- **Multi-Resolution Temporal Blocks:** Combines `tb_1h` (`1h`) for core electricity and `BESS_2h_Tank`, `tb_4h` (`4h`) for `Gas_Fuel` and `LDES_Reservoir`, and `tb_inv` (`1d`) for investment timing (with new builds unfixed on Day 1 and locked to `0.0` in Stage 2)[cite: 1, 2].
- **Storage & Grid Trade-Offs:** Compares short-duration storage (`BESS_2h_Tank` / `BESS_2h_Charge` & `Discharge`) against long-duration storage (`LDES_Reservoir` / `LDES_Charge` & `Discharge`), West-to-East transmission limits (`Line_West_Midlands`: `1,400 MW`, `Line_Midlands_Dublin`: `1,600 MW`), `Celtic_Interconnector` (`700 MW` from `France_Grid` at `€110/MWh`), and gas thermal backup (`Dublin_Gas_CCGT` and `Dublin_Gas_OCGT` at `€115/MWh_th` fuel/carbon cost)[cite: 1, 2].

## Repository Structure

```text
Ireland_3Node_Stochastic_SpineOpt/
├── index.html                    # Interactive web dashboard
├── ireland_3node_input.sqlite    # Populated SpineOpt input database
├── ireland_3node_output.sqlite   # Solved SpineOpt output database
└── ireland_3node_stochastic.jl   # Julia model & output extraction script
