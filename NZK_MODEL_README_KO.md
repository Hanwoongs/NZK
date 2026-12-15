# Net Zero Korea 전력부문 모형 (MACRO-Korea)

MacroEnergy.jl 0.3.0-rc1 기반 한국 전력부문 광역시도 단위 설비확장 및 급전 모형.

최종 수정 **2026-12-15**, Della `results_004` 기준 (Ref 완료 2026-11-22
22:36, NDC 22:32, 둘 다 7기간 OPTIMAL, 2h~2h10m 소요).

**English: [`README.md`](README.md).**

지금 모형 상태만 기술한다. 변경 이력은 `Cluster/MODEL_STATE_results_004.md`
참조.

---

## 1. 해상도

17개 도, 2021~2050년 7개 기간(5년 간격), 기간당 8,760시간 연대기 순서,
선형완화 UC, Gurobi barrier (`Method=2`, `Crossover=0`, `BarConvTol=1e-3`).

## 2. 케이스

| | Ref | NDC |
|---|---|---|
| 수요 | BAU | Net-zero |
| CO2 상한 | 없음 | 2030년부터 (2025년도 없음, §4 참조) |

## 3. 현재 가정

**태양광 `max_capacity`** — 11차 전기본 잠재량, **시나리오 1**(지자체
실조례안), 시나리오 2 아님. 전국 94.6 → 123.3 GW (2021 → 2040년 이후
고정). `Post-processing files/Limits/apply_limits.py`가 설정
(`NZK_SOLAR_SCENARIO=2`로 시나리오 2 복원 가능).

**태양광 증설속도** — 전국 `MaxNewCapacityConstraint`, 11/17과 동일:
25/25/30/30/35/35 GW per 기간 (2025~2050), 연 5~7 GW.

**석탄** — 용량 상한 없음, 폐지는 경제성에 맡김 (`can_retire=TRUE`,
`can_expand=FALSE`). Availability는 전 기간 `KR_coal=0.65` 고정 (2021 보정값,
감소 안 함).

**원자력** — `MustRunConstraint` 꺼짐, `MinFlowConstraint`
`min_flow_fraction=0.4`로 켜짐. 전국 `MaxCapacityConstraint`:
26.1/28.9/31.7/35.2/39.4/43.6 GW (2025~2050; 2040년 35.2 GW는 11차
전기본의 2038년 목표와 일치). 신규 원자력은 GNB·PUS·USN·JNA만 가능.

**풍력** — 전국 `MaxNewCapacityConstraint`, 출처 없음:

| | 2025 | 2030 | 2035 | 2040 | 2045 | 2050 |
|---|---|---|---|---|---|---|
| 육상, GW/기간 | 1.5 | 5.0 | 7.5 | 10.0 | 10.0 | 10.0 |
| 해상, GW/기간 | 0.5 | 5.0 | 10.0 | 15.0 | 15.0 | 15.0 |

**CO2** — 저장 상한 제거(`CO2StorageConstraint` 꺼짐, `rhs_policy`의
4.75 Mt/yr 값은 파일에 남아있으나 미적용). 주입 `variable_om_cost`
27.5→213.8 $/tCO2(GCAM 해양저장 기본값의 2배)로 인상, 투자비·고정O&M은 0.
NDC 2030~2050 상한은 그대로 (92/48/36/27/20.7 Mt); **NDC 2025는 상한 없음**
(`CO2CapConstraint=false`).

## 4. 2050 핵심 수치 (`results_004`)

| | Ref | NDC |
|---|---|---|
| 설비용량 | 260 GW | 326 GW |
| 발전량 | 670 TWh | 744 TWh |
| CO2 | 237 Mt | 20.7 Mt (상한) |
| 석탄 | 35.8 GW, 197 TWh | 0 |
| 원자력 | 23.3 GW | 43.6 GW (상한), 282 TWh |
| 가스 CCS | 0 | 20 GW, 128 TWh |
| 태양광 | 123.3 GW (상한에 붙음) | 123.3 GW (상한에 붙음) |
| 육상/해상 풍력 | 7.7 / 0.1 GW | 25.1 / 38.7 GW |
| 배터리 (출력/에너지) | 39 GW / 201 GWh | 51 GW / 311 GWh |
| 송전 | 101 GW | 120 GW |

## 5. 알려진 문제

1. **`co2_cap_duals.csv` 값이 이상함.** 7.6k~25k $/t인데, 시간별 가격에서
   무저감 가스가 한계비용을 결정할 때 역산한 암묵가격은 240~370 정도.
   crossover 없는 barrier가 원인으로 추정. GCAM과 비교할 땐 파일 값이
   아니라 암묵가격을 쓸 것.
2. **NDC 2025 수요가 Ref보다 낮음** (550 vs 604 TWh), 두 케이스 다 그해
   CO2 상한이 없는데도 그렇다 — 의도된 건지 미확인.
3. **태양광이 2045년부터 모든 도에서 상한에 붙음**, 두 케이스 다. 여전히
   경계값이지 경제적 결과로 확인된 게 아님.
4. **풍력 증설속도 출처 없음** — 기억에 의존(영국 해상, 독일 육상),
   GWEC/IRENA나 11차 전기본과 대조 안 됨.
5. **CO2 저장 무제한이라 NDC에서 가스 CCS가 20GW까지 커짐**, 2030~2050
   누적 저장 약 1.06 Gt. 상한이 필요할 수 있음.
6. 서울 태양광 `max_capacity`가 연구값 0.01 GW가 아니라 0.14 GW(2021
   기존설비) — `apply_limits.py`가 기존설비로 하한을 둠.
7. 예비력 마진 미확인. NDC 2050 확정용량이 첨두부하 121 GW 대비 7~8%뿐.
8. 캐시된 `Battery` 시계열(`figures/*/cache/*.npz`, M1 막대그래프)은
   **순량**(방전 + 음의 충전)이다. `flows.csv`는 충전을 충전엣지의 음수
   흐름으로 저장한다.

## 6. 그림

`figures/results_004_1123/` — M1~M7, C1~C4, `solar_potential_map_*.png`,
`NDC_2050_dispatch_weeks.png`. 송전망 그림:
`figures/transmission_compare/transmission_compare_ref_vs_ndc_results_004.png`.
가정 요약표: `figures/meeting/NZK_model_assumptions.pptx`.

## 7. 철강

아직 이 모형에 없음. 별도 브랜치, `Cluster/` 참고.
