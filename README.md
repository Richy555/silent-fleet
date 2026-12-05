# The Silent Fleet — Suryavolt Power Systems (InferWorks Hackathon 2026)

End-to-end fleet telemetry reconciliation, proactive warranty intervention list, Bengaluru area-level product strategy, interactive showroom advisor tool, and 5-slide executive presentation for **Suryavolt Power Systems**.

## Deliverables

| File | Description |
| --- | --- |
| [`Silent_Fleet_Submission_Slides.pdf`](Silent_Fleet_Submission_Slides.pdf) | Final 5-slide submission deck (Parts 1–4 + Exclusions & Financial Assumptions) |
| [`slides_5page.html`](slides_5page.html) | Print-ready HTML/SVG source used to render the 5-slide PDF |
| [`part4_showroom_tool.html`](part4_showroom_tool.html) | Interactive 3-panel Whitefield Showroom Advisor web app (`Customer Intake` → `Recommendation` → `5-Year Proof & Fleet Cases`) |
| [`part1_field_guide.md`](part1_field_guide.md) | 1-page technician/sales field guide for `fw 1.x` & `fw 2.x` telemetry thresholds |
| [`part1_telemetry_summary.csv`](part1_telemetry_summary.csv) | Reconciled unit-level health, outage, overload, and degradation metrics across all 54 units |
| [`part2_weekly_call_list.csv`](part2_weekly_call_list.csv) | Prioritized 36-unit service & upsell call list (`16` P1, `12` P2, `8` P3) with scripts |
| [`part3_area_ranking.csv`](part3_area_ranking.csv) | All 12 Bengaluru areas ranked by annual outage hours, outage duration, and product fit |
| [`pitch_script_3min.md`](pitch_script_3min.md) | 3-minute pitch script + 2-minute Q&A preparation |
| [`analyze_silent_fleet.py`](analyze_silent_fleet.py) | Reproducible zero-dependency Python telemetry reconciliation & diagnostics pipeline |

## Key Findings Summary

- **Reconciled Telemetry (Part 1):** `5,658,105` raw CSV rows unified across all `54` connected units (`25` Home UPS, `25` Solar Hybrid, `4` Grid-Tie), rescuing `1,256,935` `fw 1.x` rows (`12` units = `22.2%`) omitted from `all_devices.parquet` and fixing UTC→IST, °F→°C, inverted `ibat` sign, Year-2000 RTC resets, sentinel masking (`255%` SoC / `-40°C`), and deduplication.
- **Prioritized Call List (Part 2):** `36` actionable units (`16` P1 urgent calls this week, `12` P2 high-priority, `8` P3 net-metering/growth) + `18` healthy baseline units. Closes silent blind spots including `7` overloaded Aria units that do not log `E01` alarms.
- **Area Ranking (Part 3):** `56×` outage spread across 12 Bengaluru neighborhoods — `#1 Peenya Industrial Area` (`178.0h/yr`), `#2 Whitefield` (`124.0h/yr`, top residential/WFH showroom priority), down to `#12 Indiranagar` (`3.2h/yr`).
- **Customer Showroom Advisor (Part 4):** 5-year total cost & payback modeling built on FY25–26 BESCOM LT-1 (`₹6.92/kWh` marginal), LT-3 (`₹8.34/kWh`), Bengaluru solar yield (`115 kWh/kWp/mo`), PM Surya Ghar CFA (`₹30k–₹78k`), KERC export tariffs, maintenance, battery wear, and Gruha Jyothi checks.

## How to Run & View

1. **Open the interactive showroom advisor:** Double-click [`part4_showroom_tool.html`](part4_showroom_tool.html) (or [`slides_5page.html`](slides_5page.html)) in any modern browser — no build step or server required.
2. **Re-run telemetry analysis (Python 3.10+, standard library only):**
   ```powershell
   $env:SILENT_FLEET_DATA = "C:\path\to\silent_fleet_data"
   python analyze_silent_fleet.py
   ```
