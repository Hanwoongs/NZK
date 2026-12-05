# Ref_IS: adding iron and steel to NZK

Updated November 18, 2026.

We added six steel production routes and three retrofit options to the Della_1019 Ref case. The main connections are in place, including electricity, hydrogen, raw materials, steel demand, and CO₂. The 2021 case now uses a plant inventory to set provincial starting capacities.

**The original synthetic TDR version reported `OPTIMAL` in all seven Myopic periods.** The steel demand and process coefficients still use test assumptions. The original TDR results predate the 2021 capacity update.

## What we added

We started from the existing Ref case and kept its power-system inputs. Ref_IS uses the same 17 regions and seven periods: 2021, 2025, 2030, 2035, 2040, 2045, and 2050. The case in this folder keeps all 8,760 hours per period and the existing Monolithic/Myopic settings.

All six routes can be built once they become available:

| Steel route | First available year | Total starting capacity in 2021 (Mt/year) | Can also be retrofitted from |
| --- | --- | --- | --- |
| BF–BOF | 2021 | 53.000 | — |
| BF–BOF–CCS | 2030 | Zero | BF–BOF |
| NG–DRI–EAF | 2021 | Zero | — |
| NG–DRI–EAF–CCS | 2030 | Zero | NG–DRI–EAF |
| H₂–DRI–EAF | 2021 | Zero | NG–DRI–EAF |
| Scrap–EAF | 2021 | 26.355 | — |

The first years in the table are model assumptions, including availability of new H₂ builds from 2021. In the starting stock, the inventory has positive capacity for BF–BOF and conventional EAF only.

### 2021 starting capacity by province

The [plant inventory](auxiliary/template/steel_capacity_2021.csv) records each site's annual crude steel capacity, model region, process route, evidence category, and source location. `reported_2021` identifies a figure for 2021. Proxy rows use near-year filings or nameplate ratings from the operator and the collected September 2025 Global Iron and Steel Tracker (GEM) for plants operating by 2021.

| Province | Model region | BF–BOF (Mt/year) | Conventional EAF (Mt/year) |
| --- | --- | ---: | ---: |
| Busan | `PUS` | 0 | 2.630 |
| Incheon | `INC` | 0 | 7.000 |
| South Chungcheong | `CNA` | 12.600 | 4.400 |
| North Jeolla | `JNB` | 0 | 2.100 |
| South Jeolla | `JNA` | 22.999 | 0.500 |
| North Gyeongsang | `GNB` | 17.401 | 6.260 |
| South Gyeongsang | `GNA` | 0 | 3.465 |
| **Total** | | **53.000** | **26.355** |

The generator sums annual tonnes by province and route, divides by 8,760 hours, and writes `instance_data[*].edges.crudesteel_edge.existing_capacity` in `assets/assets_2021/steel_*.json`. The conversion uses annual rated capacity directly and adds no utilisation factor. The existing `scrap_eaf` route also represents stainless and specialty EAF steelmaking. This mapping leaves feedstock coefficients to later calibration. Provinces and routes without inventory entries have zero modeled starting stock. Those zeroes express the current coverage of the model input.

The 16 identified plants total 79.355 Mt/year. The difference of 2.245 Mt/year from the national estimate remains unallocated. [OECD Steel Outlook 2025, Table 2.1](https://www.oecd.org/en/publications/oecd-steel-outlook-2025_28b61a5e-en/full-report/growing-global-steel-excess-capacity-threatens-the-viability-of-the-global-steel-industry_2516ebff.html)

POSCO's three proxy rows total 42.06 Mt/year. The company reported 40.68 Mt/year for its two domestic sites and all routes together in 2021, so the breakdown across sites and routes still needs review. [POSCO 2021 Form 20-F, Capacity Utilization Rates](https://www.sec.gov/Archives/edgar/data/889132/000119312522125360/d271339d20f.htm)

Capacity at Hyundai Steel's Dangjin EAF after the 2020 suspension of its thin-strip line also needs confirmation. The inventory omits rolling or tube-only works, retired units, and units beginning operation after 2021.

The retrofit connections are:

```text
BF–BOF     → BF–BOF–CCS
NG–DRI–EAF → NG–DRI–EAF–CCS
NG–DRI–EAF → H₂–DRI–EAF
```

New builds and retrofit destinations are separate asset instances. A retrofit uses capacity from its source route. The two NG–DRI–EAF retrofit options share that available source capacity. Myopic runs carry solved capacities into the next period, so we only enter the starting capacities in 2021.

## How the steel sector connects to the rest of the model

- **Electricity:** steel and electrolysis use the existing `elec_<REGION>` nodes. We adapted the non-CCS BF–BOF asset so that it consumes electricity. The two custom definitions, `BFBOFSteel` and `BFBOFSteel_CCS`, are in `user_additions/assets/`.
- **DRI–EAF:** the NG and H₂ routes have no scrap input edge, following the agreed scope.
- **Hydrogen:** we added an electrolyzer and an `h2_<REGION>` node in each region. This completes the connection for the H₂ steel route; its efficiency and costs still need Korean inputs.
- **Raw materials:** iron ore and scrap come from national fixed-price supply nodes. Coal and natural gas use the existing Ref supply nodes.
- **Steel demand:** each region has a `crudesteel_<REGION>` node. Annual net supply must meet or exceed demand through `AggregatedDemandConstraint`. We do not impose a fixed hourly steel demand profile.
- **CCS:** steel CCS becomes available from 2030 and connects to the existing `co2_captured_KR` network. Residual emissions go to `co2_sink_KR`.
- **Operation:** we enabled minimum-flow and ramping constraints. Minimum flow is currently 0.0, and both hourly ramp fractions are 1.0. These are permissive placeholders.

Scrap has a national allowance of 85,000 t/year, divided by 8,760 and used as an hourly supply cap. This limits how much scrap can be used in each hour. A flexible annual scrap limit remains future work.

We kept the original Ref assets, node records, electricity demand, and CO₂ budgets. Ref_IS adds the industrial records, enables `Retrofitting=true`, and adds the required commodity and time-data entries. Other Ref settings remain unchanged, including period lengths and the 4.5% discount rate. The rc1 default for `WriteFullTimeseries` is `false`.

This handover covers steel and the connections it needs. Heat-sector integration and power-system adequacy are outside the work completed here.

## What still needs data

The remaining test assumptions carry the label `SYNTHETIC_PLACEHOLDER_NOT_KOREA_CALIBRATION`. [Template configuration](auxiliary/template/config.json)

| Item | What is there now | What we need next |
| --- | --- | --- |
| Steel demand | 10,000 t/year per region in every period | Demand by region and period. |
| Starting capacity | 2021 regional sums from the plant inventory | Replace historical proxies and fill remaining site coverage. Add ages and retirement assumptions. |
| Scrap | 85,000 t/year nationally, converted to an hourly cap | An agreed allowance and, later, a decision on a flexible annual limit. |
| Material prices | Iron ore: 100 per t; scrap: 300 per t | Korean prices and an agreed currency year. |
| Process inputs and emissions | Test material, energy, and CO₂ coefficients | Route-specific coefficients and capture quantities. |
| Costs and lifetimes | Test investment costs, fixed costs, and lifetimes | Agreed costs, lifetime, and capital recovery assumptions. |
| Hydrogen | Electrolysis efficiency of 0.7 and test costs | The hydrogen supply boundary, efficiency, costs, and heating-value basis. |
| Availability | Common settings across regions; steel CCS starts in 2030 | The regions and years in which each option should be available. |

Two system boundaries also need attention. Steel and electrolysis add electricity demand, while the original Ref demand is still present. We will need to remove any overlapping industrial load. We also need to agree on how industrial emissions enter future CO₂ budgets.

For units, steel capacity is in t/h. Iron ore and scrap coefficients are t/t steel; energy inputs are MWh/t steel. Investment cost is currency/(t/h), and fixed cost is currency/(t/h)/year. `emission_rate` and `capture_rate` are t CO₂/t steel, not percentages. Electrolyzer capacity is MW of hydrogen output.

## Getting started

Use Julia **1.13.1**, which is the version we tested. Python **3.11 or later** is needed only for regeneration and structural checks. The Python scripts do not need extra libraries.

From the NZK repository root, run:

```text
julia --startup-file=no Ref_IS/auxiliary/setup.jl
julia --startup-file=no Ref_IS/auxiliary/check_load.jl
```

Setup prepares the source and installs the recorded Julia dependencies. It may need internet access the first time. The second command loads all seven periods and checks the assets and connections. It does not create an optimizer or solve the model. Use a fresh Julia process for each command.

If the dependencies are already cached, `setup.jl --offline` uses them without downloading. `setup.jl --source-only` only prepares the source and environment files; it does not install dependencies.

When we are ready for a full-resolution solve, the command is:

```text
julia --startup-file=no Ref_IS/run.jl
```

This starts an optimization and needs a usable Gurobi license. The settings are `Method=2`, `BarConvTol=1e-3`, and `Crossover=0`, matching the local TDR trial. The final semicolon suppresses display of the returned case and solution. We have not yet tested the memory use or completion of this full-resolution solve.

## Why the source is included as a ZIP

We kept a fixed copy of standard MacroEnergy rc1 in [auxiliary/source/MacroEnergy-0.3.0-rc1.zip](auxiliary/source/MacroEnergy-0.3.0-rc1.zip), so everyone can start from the same source. It contains the runtime files and license, without the ESAG additions. It is not a full upstream repository archive with documentation and tests.

The ZIP stays unmodified. Setup checks its hashes, extracts it into `auxiliary/.runtime/MacroEnergy_rc1/`, and applies the separate [Storage output fix](auxiliary/source/storage_retrofit_output.patch) to that local copy:

```julia
retrofitted_capacity(g::AbstractStorage) = 0.0;
```

Without this accessor, capacity output can fail in a Myopic run with `Retrofitting=true` when storage is present. We tested the fix with `Storage` and `LongDurationStorage`, and used it in the successful TDR run. It changes an output accessor, not the constraint library. We have not tested PF.

Setup also creates an isolated Julia environment under `auxiliary/.runtime/`. The run scripts select it automatically. The repository's original `src/` and `run_env/` remain unchanged. Git ignores the extracted source and local environment; the ZIP, patch, and dependency list stay with the case.

Repeated setup checks the existing files. If it finds unexpected source or environment changes, it stops and preserves them. The source hashes and provenance details are in [auxiliary/source/source_manifest.toml](auxiliary/source/source_manifest.toml).

## Where to make changes

The top level keeps the usual model files and the run entry point. Setup, source, parameters, and validation records are grouped under `auxiliary/`.

```text
Ref_IS/
  assets/, system/, settings/   model inputs
  user_additions/assets/       custom BF–BOF definitions
  system_data.json             case definition
  run.jl                       start the full-resolution solve
  README.md                    this handover
  auxiliary/
    setup.jl                   prepare the local runtime
    check_load.jl              check the case without solving
    runtime.jl                 shared source and environment checks
    template/                  parameters, generator, and validator
    source/                    rc1 ZIP, Storage patch, and source notes
    environment/               recorded Julia dependency files
    validation/                check results and provenance
    template_manifest.json     generated-input and source hashes
    .runtime/                  generated locally; ignored by Git
```

For starting steel capacity, edit `auxiliary/template/steel_capacity_2021.csv`. Other parameter changes go in `auxiliary/template/config.json`. Then run:

```text
python -B Ref_IS/auxiliary/template/build_template.py
python -B Ref_IS/auxiliary/template/build_template.py --check
python -B Ref_IS/auxiliary/template/validate_template.py
julia --startup-file=no Ref_IS/auxiliary/check_load.jl
```

The generator reads the sibling `Ref/` baseline and the prepared rc1 source. It updates the model inputs and custom assets. It leaves this README, the setup scripts, the ZIP, and the dependency files alone.

The generator will stop if it would overwrite a manually edited generated file. It records the starting-capacity CSV hash in the manifest and normalizes text line endings for Windows and Linux checkouts.

## What we have tested

### The local TDR run

We used **24 representative 48-hour periods per model period**, or 1,152 representative hours. The 48-hour duration retained the existing 36-hour nuclear minimum up/down constraints. The time weights represent a full year.

All seven Myopic periods reported `OPTIMAL`, with an overall run status of `OK`. The recorded elapsed time was 1,286.261 seconds, including setup and output. That is the result from our local test, not a runtime estimate for another computer or the full-resolution case.

We also checked the steel results:

- All 782 matched capacity carry-over comparisons agreed in the exported values.
- All three retrofit links had positive additions. The shared source limits held, and source/target mismatches were below 1.1e-16 t/h.
- Steel CCS became available from 2030 as intended.
- All 119 region-period annual steel-demand lower bounds were met.
- The largest steel capacity accounting residual was 8.63e-5 t/h under the selected solver settings. We have not tested tighter tolerances.

This gives us evidence that the steel routes and retrofit connections can run with the current test inputs. Korean parameter calibration and comparison with a full-resolution solve are still ahead of us. The TDR case and its results are not included in this folder.

### The full-resolution template and setup

The case in this clone passed setup, regeneration, structural validation, and loading of all seven periods. We confirmed that it uses the extracted rc1 source with the Storage fix. No optimizer was created during these checks.

We also compared all 139 model files with the earlier clean delivery. The only byte differences were line-ending normalization; model values and structure were unchanged. The original Ref and NDC files remain unchanged.

Earlier small synthetic tests covered routes, new builds, flow equations, retrofits, electrolysis, ramping, and aggregate demand. They checked 35 steel flow relationships across all six routes.

Rechecking with the diagnostics repair candidate resolved the steel coverage gap without adding warnings or errors; see [results and coverage limits](auxiliary/validation/diagnostics/README.md).

Inherited messages about optional locations, Myopic defaults, and default time weights may still appear. We have not suppressed them. Full-resolution optimization, PF, and a TDR/full-resolution comparison have not been tested.

The detailed records are available in the [load check](auxiliary/validation/load_check.json), [static checks](auxiliary/validation/static_integration_checks.json), and [setup checks](auxiliary/validation/setup_checks.json). The next modeling task is to replace the placeholders and settle the electricity-demand and CO₂-accounting boundaries.
