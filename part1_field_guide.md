# Suryavolt Connected Fleet — One-Page Field Guide (Part 1)
**Prepared for:** Meera Raghunath (COO) | **Fleet Scope:** 54 connected units in Bengaluru (May 2025 – April 2026)

---

## 1. What Our Three Machines Do Inside a Home
> *"Not every product we sell is the same kind of machine."* — Arjun Nair

| Machine Type (`system_type`) | How It Works Inside the Home | Why Suryavolt Sells It | Fleet Count |
|---|---|---|---|
| **Home UPS** (`home_ups`) *e.g. Aria 800 – Connect 3750* | **Wall-only backup.** Charges a battery from BESCOM mains; instantly powers essential circuits when grid power fails. | Lowest upfront cost (₹4,800+) for apartments/renters with no roof access or infrequent outages. | **25 units** (all lead-acid) |
| **Solar Hybrid** (`solar_hybrid`) *e.g. Helios 1150 – 8750* | **Wall + Roof + Battery.** Takes solar power from rooftop panels first (when configured `solar_first`), runs home loads, charges LFP battery, and falls back to grid/battery during outages. | Best for areas with frequent/long outages + rooftop space: cuts monthly bills *and* keeps lights on when BESCOM drops. | **25 units** (all LFP) |
| **Grid-Tie Solar** (`grid_tie_solar`) *e.g. Helios GT 3K / 5K* | **Roof-only, no battery.** Converts rooftop DC solar to AC and exports surplus directly to BESCOM via a bi-directional meter. **Shuts off during grid outages** (anti-islanding safety). | Maximum bill reduction per rupee in ultra-reliable grid areas (like Indiranagar, avg 3.2 hrs/yr outage) where backup batteries aren't needed. | **4 units** (no battery) |

---

## 2. Telemetry Export Dictionary (Unified 1.x + 2.x Schema)
*Note: 12 older units on firmware `1.x` (1,256,935 rows = 22.2% of telemetry) are missing from `all_devices.parquet` and use legacy column names/units.*

| Metric (2.x Name / 1.x Name) | Unit (Normalized) | 1.x Translation Rule | What It Measures & Why a Manufacturer Records It |
|---|---|---|---|
| `device_id` / `unit` | Text (`SV-0001`) | Insert hyphen (`SV0020` → `SV-0020`) | Links 5-minute sensor snapshots to hardware specs & area in `devices.csv`. |
| `timestamp` / `ts` | IST (`YYYY-MM-DD HH:MM:SS`) | Unix UTC sec → **+5h30m IST**; sort out-of-order rows | Measures outage durations, peak-hour load patterns, and daytime solar curves. |
| `grid_voltage_v` / `vac_in` | Volts (`V`) | Same | Detects BESCOM blackouts (`<50 V`), brownouts/sags (`<190 V`), and surges (`>255 V`). |
| `grid_power_w` / `p_grid` | Watts (`W`) | Same (`<0` = exporting) | Tracks power bought from BESCOM vs. exported (`<0`). Proves bill savings or zero-export curtailment. |
| `pv_power_w` / `p_pv` | Watts (`W`) | Same | Solar harvest from roof panels. Zero at midday flags shading, broken wiring, or `utility_first` misconfiguration. |
| `load_power_w` / `p_out` | Watts (`W`) | Same | Real-time household demand on backup circuits. Catches post-install appliance creep (e.g., adding a 2nd AC). |
| `battery_voltage_v` / `vbat` | Volts (`V`) | Same | Critical health proxy for lead-acid units (which lack BMS `SOH`): voltage sag under load signals sulfation/end-of-life. |
| `battery_current_a` / `ibat` | Amps (`A`) | **Flip sign** (`1.x` `+` = charging → `2.x` `+` = discharging) | Measures charge/discharge C-rate stress and distinguishes trickle float from active load. |
| `battery_soc_pct` / `soc` | Percent (`%`) | Mask sentinel `255%` | Remaining fuel gauge (`0–100%`). Reveals Depth of Discharge (`DoD = 100% - min SoC`) and 11 AM saturation. |
| `battery_soh_pct` / `soh` | Percent (`%`) | Empty on lead-acid | Daily BMS health score (`100%` = factory capacity). Tracks cumulative capacity fade for LFP warranty prediction. |
| `battery_temp_c` / `tbat` | °C | **`1.x` is °F → `(°F − 32) × 5/9`**; mask `-40°C` | Heat accelerates chemical decay (~2× fade per +10°C); flags poor ventilation or chronic overload heating. |
| `cell_imbalance_mv` / `dv_cell` | Millivolts (`mV`) | Empty on lead-acid | Voltage spread between strongest & weakest LFP cell. **Earliest leading indicator of battery failure.** |
| `battery_status` / `state` | Category | `CHG`/`DSG`/`IDLE` → lowercase | Operating state (`charging`, `discharging`, `idle`). Explains *what* battery is doing, not *why* (must pair with `vac_in`/`p_pv`). |
| `fault_code` / `err` | Code (`E00–E06`) | `0–6` → `E00–E06`; quarantine `17`, `33` | `E01` Overload, `E02` Over-temp, `E03` Low-batt cutoff, `E04` Cell imbalance, `E05` Grid out-of-range, `E06` Sensor fault. *(Basic Aria models omit faults.)* |
| `cycle_count` / `cyc` | Integer | Same | Cumulative charge/discharge cycles; a sharp drop to `0` reveals an unlogged mid-year battery replacement. |

---

## 3. What “Healthy (SOH)” vs. “Worrying (DoD & Stressors)” Looks Like
Across 54 fleet units, **early failure is driven by heat, cell imbalance, overload, and deep Depth of Discharge (`DoD`)**:

| Signal | Healthy (Green) | Watch / Warning (Amber) | Worrying / Pre-Failure (Red) — Action Required |
|---|---|---|---|
| **LFP `battery_soh_pct` (SOH)** | `> 92%` (gentle fade `~0.25–0.35%/mo`) | `90% – 92%` (`~0.4–0.5%/mo` fade) | **`< 90%`** or fade **`> 0.55%/mo`** *(e.g. `SV-0044` at `86.4%`, `SV-0019` at `87.7%`)* |
| **LFP `cell_imbalance_mv`** | `< 35 mV` | `35 – 49 mV` | **`≥ 50 mV`** *(All 3 mid-year LFP failures hit `72–84 mV` avg & `E04` before replacement)* |
| **Lead-Acid Discharge Voltage** *(12V normalized)* | `12.30 – 12.65 V` | `12.10 – 12.29 V` | **`≤ 12.10 V`** under normal load *(e.g. `SV-0005`, `SV-0020` sagging to `11.81 V`)* |
| **Depth of Discharge (`DoD`)** | Lead-Acid `< 35%` p90; LFP `< 60%` p90 | Lead-Acid `35–50%` p90; LFP `60–80%` | **Lead-Acid `> 50%` p90 / `> 80%` max**; **LFP `> 80%` p90 + `E03` cutoffs** |
| **Battery Temp (`battery_temp_c`)** | `24 – 31°C` (Bengaluru ambient) | `32 – 37°C` | **Avg `> 33°C` in summer or peaks `≥ 40°C`** *(correlates with overload + rapid SOH fade)* |
| **Load vs. Inverter Rating** | `load_power_w ≤ 85%` of `rated_w` | Brief motor surges `< 5 hrs/mo` | **Sustained `> rated_w` (`> 10 hrs/mo` or `E01` alarms)** *(drives both heat & battery death)* |
