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
```

## Core Methodology & Model Formulation

### 1. Stochastic Two-Stage Objective
The model minimizes expected total system cost across Stage 1 (`Stage1_Root`) and weighted Stage-2 weather scenarios $\omega \in \{\text{Normal\_Winter}, \text{Severe\_Dunkelflaute}, \text{High\_Wind\_Curtailment}\}$ with weights $w_\omega \in \{0.50, 0.25, 0.25\}$[cite: 1, 2]:

$$\min \; C_{\text{Stage 1}} + \sum_{\omega} w_\omega \, C_{\text{Stage 2}}(\omega)$$

Investment decisions are made in Stage 1 (`Stage1_Root`) with post-Day-1 new-build additions fixed to zero (`investment_count_fix_new` / `storage_investment_count_fix_new` set to `0.0` from `2030-01-08T00:00:00`), while operational dispatch, imports, storage charging/discharging, and curtailment adapt to each weather branch[cite: 1].

### 2. Multi-Resolution Temporal & Storage Dynamics
- **Temporal Resolutions:** Operational dispatch runs at `1h` (`tb_1h`), while `LDES_Reservoir` and `Gas_Fuel` use `4h` (`tb_4h`) and investments use `1d` (`tb_inv`).
- **Storage Technologies:**
  - **2-Hour BESS (`BESS_2h_Tank`):** `1 MWh` per storage unit, candidate bound `1,000 MWh`, storage investment cost `€160/MWh-week`, self-discharge `0.001`, converter candidate `500 MW` (`€300/MW-week` charge cost, one-way efficiency $\sqrt{0.88}$).
  - **48-Hour LDES (`LDES_Reservoir`):** `1 MWh` per storage unit, candidate bound `24,000 MWh`, storage investment cost `€15/MWh-week`, self-discharge `0.0002`, converter candidate `500 MW` (`€450/MW-week` charge cost, one-way efficiency $\sqrt{0.75}$).
- **Nodal Slack Penalty:** `10,000.0` on `West_NW_Wind`, `Midlands_Storage`, and `Dublin_East`[cite: 1].

### 3. Network & Generation Assets
- **Transmission:** Bidirectional `Line_West_Midlands` (`1,400 MW`, `1%` loss) and `Line_Midlands_Dublin` (`1,600 MW`, `1%` loss), plus directional `Celtic_Interconnector` (`France_Grid` $\to$ `Dublin_East`, `700 MW`, `0.97` ratio).
- **VRE & Thermal Units:** `West_Onshore_Wind` (`1,500 MW` existing), `Dublin_Offshore_East` (`400 MW` existing), `Dublin_Solar_PV` (`600 MW` existing), `Dublin_Gas_CCGT` (`2,800 MW`, efficiency `0.55`), and `Dublin_Gas_OCGT` (`800 MW`, efficiency `0.38`)[cite: 1].

## Key Benchmark Findings

Interactive exploration of the results and scenario comparisons is available in [`index.html`](./index.html)[cite: 1]. From the reference run (`SpineOpt v1.2.0` + `HiGHS 1.16.0`), the **Expected Total System Cost** is **€29.34 Million** (`2.934153318140086e7`, status `OPTIMAL`)[cite: 2].

### 1. Stage-1 Optimal Investments (`Stage1_Root`)

| Asset / Storage Node | Newly Invested | Total / Energy Capacity |
| :--- | :---: | :---: |
| `Dublin_Offshore_East` | `1,600.0 MW` | `2,000.0 MW` total |
| `West_Onshore_Wind` | `2,090.3 MW` | `3,590.3 MW` total |
| `LDES_Charge` | `326.4 MW` | `326.4 MW` total |
| `BESS_2h_Charge` | `114.1 MW` | `114.1 MW` total |
| `LDES_Reservoir` | — | `10,311.0 MWh` |
| `BESS_2h_Tank` | — | `549.6 MWh`[cite: 2] |

### 2. Stage-2 Operational Outcomes by Weather Realization (`Days 2–7`)

| Metric | `Normal_Winter` | `Severe_Dunkelflaute` | `High_Wind_Curtailment` |
| :--- | :---: | :---: | :---: |
| West Wind Available / Dispatched | `258,498 / 232,596 MWh` | `93,059 / 92,619 MWh` | `436,000 / 229,071 MWh` |
| West Wind Curtailed | `25,902 MWh` (`10.0%`) | `441 MWh` (`0.5%`) | `206,929 MWh` (`47.5%`) |
| East Offshore / Celtic Imports | `161,280 / 67,549 MWh` | `64,320 / 99,738 MWh` | `226,560 / 5,848 MWh` |
| Gas Backup Generation | `945 MWh` (`0.2%` of demand) | `247,209 MWh` (`49.5%` of demand) | `0 MWh` (`0.0%` of demand) |
| Storage Discharged (`BESS` / `LDES`) | `3,421 / 10,749 MWh` | `3,092 / 10,307 MWh` | `3,092 / 13,687 MWh`[cite: 2] |

### 3. Storage State-of-Charge (SOC) Summary

| Storage Node | Scenario | Start SOC | Max SOC | Min SOC |
| :--- | :--- | :---: | :---: | :---: |
| `BESS_2h_Tank` | `Stage1_Root` | `114.0 MWh` | `455.2 MWh` | `114.0 MWh` |
| `BESS_2h_Tank` | `Normal_Winter` | `430.8 MWh` | `549.6 MWh` | `-0.0 MWh` |
| `BESS_2h_Tank` | `Severe_Dunkelflaute` | `430.8 MWh` | `549.6 MWh` | `-0.0 MWh` |
| `BESS_2h_Tank` | `High_Wind_Curtailment` | `430.8 MWh` | `549.6 MWh` | `-0.0 MWh` |
| `LDES_Reservoir` | `Stage1_Root` | `1,304.4 MWh` | `2,602.2 MWh` | `1,304.4 MWh` |
| `LDES_Reservoir` | `Normal_Winter` | `2,600.1 MWh` | `4,461.2 MWh` | `0.0 MWh` |
| `LDES_Reservoir` | `Severe_Dunkelflaute` | `2,600.1 MWh` | `2,664.9 MWh` | `0.0 MWh` |
| `LDES_Reservoir` | `High_Wind_Curtailment` | `2,600.1 MWh` | `10,311.0 MWh` | `0.0 MWh`[cite: 2] |

## How to Run Locally

### 1. View the Dashboard
Open `index.html` in a web browser (or serve the folder with a local static HTTP server such as `python -m http.server`)[cite: 1].

### 2. Re-Run the SpineOpt Julia Model
1. Ensure **Julia** is installed with `SpineOpt` (`v1.2.0` tested), `SpineInterface` (`v1.0.1` tested), `JuMP`, `Dates`, and `Printf` (and a compatible LP/MILP solver such as `HiGHS`)[cite: 1, 2].
2. Open a terminal in the project directory (`Ireland_3Node_Stochastic_SpineOpt`) and run[cite: 1, 2]:

```bash
julia ireland_3node_stochastic.jl
