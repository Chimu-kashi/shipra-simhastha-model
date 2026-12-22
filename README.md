# Carrying Capacity Modeling and Dynamic Assimilative Capacity of the Shipra River (`shipra-simhastha-carrying-capacity`)

A reach-scale water-quality and dual-constraint carrying capacity modeling framework for a **12-km urban stretch of the Shipra River at Ujjain** during extreme mass immersion events (**Simhastha Kumbh**, with **Simhastha 2028** as the planning horizon). It links daily organic pollutant loads, reach-scale dilution and first-order decay, Streeter–Phelps dissolved oxygen (DO) sag, and ghat-space vs. water-quality bathing limits across **pre- (`T-90` to `T-1`)**, **syn- (`T` to `T+30`)**, and **post-Simhastha (`T+31` to `T+120`)** phases[cite: 1, 2, 3].

> **Planning Disclaimer:** Current baseline inputs are literature-based assumptions rather than field measurements. Outputs represent relative magnitudes and scenario comparisons for planning and sensitivity analysis, awaiting field calibration ahead of Simhastha 2028[cite: 2, 3, 6].

---

## Project Overview

Traditional crowd estimates focus on physical ghat space (`people/m²`), while water-quality assessments focus on concentration benchmarks (`mg/L`) without translating them into daily safe bather limits[cite: 1, 2]. This project bridges both using **CPCB Class B outdoor bathing criteria** (**BOD $\le 3\text{ mg/L}$** and **DO $\ge 5\text{ mg/L}$**) across a 12-km reach receiving baseline Ujjain and Khan River sewage, bathing loads, temporary camp loads, and post-event legacy debris/sediment loads[cite: 1, 2, 3]:

* **Daily BOD Load ($L$):** Combines baseline city sewage ($L_b$), direct bathing load ($N_{\text{bath}} \cdot \beta$), temporary resident untreated sewage ($N_{\text{res}} \cdot \sigma \cdot \varphi$), and post-event decaying legacy load ($L_r$)[cite: 1, 3].
* **Assimilative Capacity & Required Flow:** Computes dilution-only capacity ($AC_d$), decay-credited effective capacity ($AC_{\text{eff}}$), and required flow ($Q_{\text{req}}$) over travel time $t = X/u$[cite: 3].
* **Dissolved Oxygen Sag:** Applies the Streeter–Phelps formulation to estimate critical time ($t_c$), critical deficit ($D_c$), and minimum DO against saturation at $\sim 30^\circ\text{C}$ ($\text{DO}_{\text{sat}} = 7.6\text{ mg/L}$)[cite: 3, 4].
* **Dual-Constraint Carrying Capacity:** Compares Physical Carrying Capacity ($\text{PCC} \approx 4.3\text{ million bathers/day}$ for $48{,}000\text{ m}^2$ usable area, $1.0\text{ m}^2/\text{person}$, $12\text{ min}$ bathing time, $18\text{ h}$ operating window) against Ecological Carrying Capacity ($\text{ECC}$), taking $\min(\text{PCC}, \text{ECC})$[cite: 1, 3, 4, 5].

---

## Key Modeling Scope

* **Static Scenarios (`S1`–`S5`):** Pre-event baseline (`S1`, $8\text{ m}^3/\text{s}$), unmitigated peak (`S2`, $25\text{ m}^3/\text{s}$, $11{,}550\text{ kg/d}$ BOD, $Q_{\text{req}} \approx 70.4\text{ m}^3/\text{s}$), counterfactual unmitigated no-augmentation peak (`S3`, $8\text{ m}^3/\text{s}$), mitigated peak (`S4`, $25\text{ m}^3/\text{s}$, $\varphi = 0.03$, $\beta$ reduced by $30\%$, load $6{,}960\text{ kg/d}$, corrected $Q_{\text{req}} \approx 42.4\text{ m}^3/\text{s}$), and post-event tapering (`S5`, $10\text{ m}^3/\text{s}$ with $1{,}500\text{ kg/d}$ legacy load)[cite: 1, 4].
* **121-Day Dynamic Simulation (`T-30` to `T+90`):** Evaluates daily trajectories across **Pathway A** (unmitigated), **Pathway B** (event loads treated as in `S4`), and **Pathway C** (Pathway B plus a $70\%$ baseline city load cut), incorporating peak bathing days (`T`, `T+12`, `T+24` at $3.0\text{M}$ bathers/day vs. $0.5\text{M}$ on other festival days), temporary resident tapering, and exponential legacy decay ($\lambda = 0.05/\text{d}$, half-life $\approx 14\text{ d}$, dropping below $10\%$ after $\sim 46\text{ d}$)[cite: 1, 4, 5, 6].
* **One-at-a-Time (OAT) Sensitivity & Management Targets:** Ranks how $\varphi$, $Q$, $C_b$, $L_b$, $k_d$, and $\beta$ shift $\text{ECC}$ around Pathway C ($\sim 1.6\text{M}$ bathers/day), and summarizes phase-specific targets (including $\ge 10\text{ m}^3/\text{s}$ staged post-event flow and a $\ge 60$-day post-event monitoring window across 4–6 stations)[cite: 1, 5, 6].

---

## Tech Stack

* **Backend & Modeling:** Python (BOD mass balance, Streeter–Phelps DO sag, dual-constraint capacity, 121-day simulation, OAT sensitivity, and REST API)[cite: 1, 3, 4, 5]
* **Database:** SQL (SQLite / PostgreSQL for storing scenario runs, daily trajectories, and sensitivity outputs)[cite: 1]
* **Frontend:** HTML, CSS, and JavaScript charting/dashboard components (scenario comparisons, 121-day BOD/DO plots, interactive what-if controls, and phase targets)[cite: 1]
* **Planned Extensions (Future Work):** QUAL2E river quality validation, Monte Carlo / global sensitivity analysis, fecal coliform & nutrient modules, and field calibration from 4–6 monitoring stations[cite: 1, 6, 7]

---

## Suggested Repository Layout

```text
shipra-simhastha-carrying-capacity/
├── README.md
├── requirements.txt
├── config.py              # Baseline parameters (Table I) & scenario/pathway schedules
├── model_engine.py        # Core BOD, DO sag, PCC & ECC equations + verification checks
├── simulation.py          # Static scenarios (S1-S5), 121-day run & OAT sensitivity
├── db.py                  # SQL schema & persistence helpers
├── app.py                 # API server exposing simulation & sensitivity endpoints
└── frontend/              # Interactive JS dashboard (charts, sliders & target views)
```

---

## Quick Start (Local Development)

1. **Clone the repository and enter the project folder:**
   ```bash
   git clone <your-repo-url>
   cd shipra-simhastha-carrying-capacity
   ```
2. **Create and activate a virtual environment, then install dependencies:**
   ```bash
   python -m venv .venv
   # On Linux/macOS:
   source .venv/bin/activate
   # On Windows (PowerShell):
   .venv\Scripts\Activate.ps1

   pip install -r requirements.txt
   ```
3. **Initialize the database, run simulations, and start the app:**
   ```bash
   python simulation.py
   python app.py
   ```
   *(Update the exact entry-point commands above once `simulation.py` and `app.py` are created.)*

---

## 6-Week Solo Build Roadmap

* **Week 1:** Planning, literature review, parameter/scenario lock, and proposal finalization.
* **Week 2:** Environment setup, SQL schema, and initial Python math engine (`model_engine.py`).
* **Week 3:** Static scenarios (`S1`–`S5`), 121-day simulation (`Pathways A–C`), API/SQL hookup, and first working demo.
* **Week 4:** OAT sensitivity view, interactive "What-If" sliders (`PCC` vs. `ECC` & peak-hour pressure), and phase-specific management/monitoring summary.
* **Week 5:** Edge-case and mass-balance testing, result audit, and CSV/JSON export verification.
* **Week 6:** Final report, code cleanup/documentation, and live project demonstration (with backup screen recording).

---

## Authors & Context

* **Lead Author:** Aashray Ajay Kashi (Roll / ID: `0808DS241002`), Data Science, IES – IPS Academy, Indore (`Navinbarod2007@gmail.com`)
* **Co-Author:** Faijan Hussain (Roll / ID: `0808DS241042`), Data Science, IES – IPS Academy, Indore
* **Project Group:** Group No. 227 — *Carrying Capacity Modeling and Dynamic Assimilative Capacity of the Shipra River during Extreme Mass Immersion Events: Pre-, Syn-, and Post-Simhastha Dynamics*
```[cite: 1, 2]
