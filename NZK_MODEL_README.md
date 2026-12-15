# Net Zero Korea — Power Sector Model (MACRO-Korea)

Provincial capacity expansion and dispatch model for South Korea's power
sector, built on MacroEnergy.jl 0.3.0-rc1.

Last updated **2026-12-15**, matching Della `results_004` (Ref finished
2026-11-22 22:36, NDC 22:32, both 7 periods OPTIMAL, 2h–2h10m wall time).

**한국어판: [`README_KO.md`](README_KO.md).**

This describes the model as it currently stands. For the change history,
see `Cluster/MODEL_STATE_results_004.md`.

---

## 1. Resolution

17 provinces, 2021–2050 in 7 myopic periods (5-year steps), 8,760
chronological hours per period, linearly relaxed unit commitment, Gurobi
barrier (`Method=2`, `Crossover=0`, `BarConvTol=1e-3`).

## 2. Cases

| | Ref | NDC |
|---|---|---|
| Demand | BAU | Net-zero |
| CO2 cap | off | on from 2030 (2025 off too, see §4) |

## 3. Current assumptions

**Solar `max_capacity`** — 11th Basic Plan potential, **scenario 1**
(지자체 실조례안, actual local setback ordinances), not scenario 2. National
total 94.6 → 123.3 GW (2021 → 2040+, flat after). Set by
`Post-processing files/Limits/apply_limits.py`
(`NZK_SOLAR_SCENARIO=2` restores scenario 2).

**Solar build rate** — national `MaxNewCapacityConstraint`, unchanged since
11/17: 25 / 25 / 30 / 30 / 35 / 35 GW per period (2025–2050), i.e. 5–7 GW/yr.

**Coal** — no capacity ceiling; retirement left to economics
(`can_retire=TRUE`, `can_expand=FALSE`). Availability flat `KR_coal=0.65`,
all periods (the 2021 calibration value, not declining).

**Nuclear** — `MustRunConstraint` off, `MinFlowConstraint` on at
`min_flow_fraction=0.4`. National `MaxCapacityConstraint`: 26.1 / 28.9 /
31.7 / 35.2 / 39.4 / 43.6 GW (2025–2050; 35.2 GW in 2040 matches the 11th
Basic Plan's 2038 target). New nuclear only in GNB, PUS, USN, JNA.

**Wind** — national `MaxNewCapacityConstraint`, no cited source:

| | 2025 | 2030 | 2035 | 2040 | 2045 | 2050 |
|---|---|---|---|---|---|---|
| Onshore, GW/period | 1.5 | 5.0 | 7.5 | 10.0 | 10.0 | 10.0 |
| Offshore, GW/period | 0.5 | 5.0 | 10.0 | 15.0 | 15.0 | 15.0 |

**CO2** — storage limit removed (`CO2StorageConstraint` off; the 4.75 Mt/yr
`rhs_policy` is still in the file but not enforced). Injection
`variable_om_cost` raised 27.5 → 213.8 \$/tCO2 (2× GCAM's offshore default);
investment and fixed O&M zeroed. NDC's 2030–2050 cap is unchanged (92 / 48 /
36 / 27 / 20.7 Mt); **NDC 2025 has no cap** (`CO2CapConstraint=false`).

## 4. 2050 headline numbers (`results_004`)

| | Ref | NDC |
|---|---|---|
| Installed capacity | 260 GW | 326 GW |
| Generation | 670 TWh | 744 TWh |
| CO2 | 237 Mt | 20.7 Mt (cap) |
| Coal | 35.8 GW, 197 TWh | 0 |
| Nuclear | 23.3 GW | 43.6 GW (cap), 282 TWh |
| Gas CCS | 0 | 20 GW, 128 TWh |
| Solar | 123.3 GW (at cap) | 123.3 GW (at cap) |
| Onshore / offshore wind | 7.7 / 0.1 GW | 25.1 / 38.7 GW |
| Battery (power / energy) | 39 GW / 201 GWh | 51 GW / 311 GWh |
| Transmission | 101 GW | 120 GW |

## 5. Known issues

1. **`co2_cap_duals.csv` looks wrong.** 7.6k–25k \$/t, against ~240–370
   implied by hourly prices where unabated gas is marginal. Suspect barrier
   without crossover. Use the implied price, not the file, against GCAM.
2. **NDC 2025 demand is below Ref** (550 vs 604 TWh) even with no CO2 cap in
   either case that year — not yet confirmed as intended.
3. **Solar sits on its cap in every province by 2045, both cases.** Still a
   bound, not confirmed as an economic result.
4. **Wind build rates have no source** — recalled from memory (UK offshore,
   German onshore), not checked against GWEC/IRENA or the 11th Basic Plan.
5. **Unlimited CO2 storage drives 20 GW of gas CCS in NDC**, ~1.06 Gt stored
   over 2030–2050 cumulative. A cap may be needed.
6. Seoul solar `max_capacity` is 0.14 GW (2021 existing capacity), not the
   study's 0.01 GW — `apply_limits.py` floors it at existing capacity.
7. No reserve margin check. NDC 2050 firm capacity is ~7–8% above the
   121 GW peak.
8. The cached `Battery` series (`figures/*/cache/*.npz`, M1 bars) is
   **net** (discharge + negative charge). `flows.csv` stores charging as
   negative flow on the charge edge.

## 6. Figures

`figures/results_004_1123/` — M1–M7, C1–C4, `solar_potential_map_*.png`,
`NDC_2050_dispatch_weeks.png`. Transmission map:
`figures/transmission_compare/transmission_compare_ref_vs_ndc_results_004.png`.
Assumption table: `figures/meeting/NZK_model_assumptions.pptx`.

## 7. Iron and steel

Not part of this model yet. Separate branch, see `Cluster/` notes.
