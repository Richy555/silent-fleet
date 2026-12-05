# 3-Minute Pitch Script to Meera (COO) & Judges

**0:00 – 0:30 | Hook & Part 1 — Learn the Machine (Slide 1)**
> "Meera, before touching a single chart, we fixed a blind spot: the platform team's `all_devices.parquet` silently drops **12 older firmware 1.x units**—22% of our connected fleet (1.26M rows). We unified all 54 units across our three distinct product families: wall-only Home UPS, wall+roof Solar Hybrids, and no-battery Grid-Tie Solar. Why does the same battery last 5 years in one home and die in 14 months in another? Our data proves it comes down to **Depth of Discharge, thermal stress, and cell imbalance**: healthy LFP packs keep cell imbalance below 35 mV, while every battery that failed mid-year spiked to 72–84 mV weeks before its `E04` replacement."

**0:30 – 1:15 | Part 2 — Who to Call This Week (Slide 2)**
> "Dinesh’s +31% warranty claims and Rohan’s five complaints are the exact same five field failures. Out of 54 units, **36 need outreach** and **16 are P1 urgent calls this week**:
> - **Imminent battery failures:** `SV-0044` is at 86.4% SOH and 76.8 mV cell imbalance; `SV-0054` already killed one battery in October and is still pulling 3,723W on a 2,200W inverter; five more LFP units (`SV-0019, 13, 38, 14, 17`) have dropped below 90% SOH.
> - **Silent overloads:** Seven basic Aria units—like `SV-0011` and `SV-0036`—never log `E01` fault codes, yet run overloaded 90 hours a month, cooking 100Ah lead-acid batteries to 87–91% DoD. And `SV-0046` jumped from zero to 90 hours of overload in March alone.
> - **Quick ₹600 wins:** Three 3 kWp solar owners (`SV-0002, 18, 21`) generated only 16–46 kWh all year because their inverters are stuck in `utility_first` mode—a ₹600 `SVC-CONFIG` visit saves them ~₹20,000 a year."

**1:15 – 2:00 | Part 3 — Where to Sell & What to Sell (Slide 3)**
> "Kavya is 100% right: Bengaluru is four completely different power markets, with outage hours varying **56×** across the city.
> - **Indiranagar** averages **3.2 outage hours/year** (97% under 15 minutes, 7.8 min average)—pushing 3,750 VA backup units there makes no sense; sell **Helios Grid-Tie 3K/5K** or compact **Aria Pro 1000**.
> - **Peenya** is our #1 commercial grid-stress hub (**178 hrs/yr** outages, up to 305 min).
> - **Whitefield** is our **#1 Residential/WFH Showroom Hub**: largest fleet share (7 units), **124 outage hours/year** up to nearly 5 hours long, 50% overload rate, and 67% deep DoD. That’s where we put our flagship **Helios 2750/3750 + LFP + Net-Metered PV**."

**2:00 – 2:40 | Part 4 — “So What Should I Buy?” (Slide 4)**
> "In our Whitefield Showroom Advisor, a salesperson enters the customer’s monthly bill, budget, roof size, and essential loads, and sees every option in **rupees and months**—starting with **buying nothing new**. Using real FY 2025–26 BESCOM tariffs (₹6.92/kWh marginal) and PM Surya Ghar subsidies (₹30k–₹78k):
> - For `SV-0009` (no overload, dying 100Ah battery), a ₹28k drop-in LFP stops battery death, or ₹1.09L net Solar Hybrid pays back in **90 months** (even after ₹2,400/yr maintenance).
> - For `SV-0011` (overloaded 800W unit), upgrading to `HELIOS-2750` + LFP + 2 kWp PV eliminates 448 hrs/yr of overload and pays back in **90 months**.
> - And for `SV-0028` (already owns a healthy 3 kWp hybrid wasting 97 hrs/yr after 11 AM), the honest answer is **buy zero new hardware**—just ₹4,600 for `SVC-CONFIG` + a BESCOM net meter, paying back in **29 months** after AMC."

**2:40 – 3:00 | Slide 5 — What We Left Out & Close**
> "We excluded 240 Year-2000 RTC-reset rows in `SV-0054`, masked 199 impossible `255%` SoC and `-40°C` thermistor sentinels, quarantined 235 undocumented 1.x codes (`17` and `33`), and never counted Wi-Fi offline gaps as grid outages. Every number on these slides traces straight to `analyze_silent_fleet.py`. Thank you—ready for questions."

---

### Likely 2-Minute Q&A Prep
1. **"Why Whitefield instead of Peenya for Part 4?"** Peenya (`Commercial`, 178h/yr) is #1 for B2B heavy industrial backup, whereas Part 4 models a homeowner walking in with a monthly domestic bill, roof, and household appliances—and Whitefield is #1 among residential/IT-corridor hubs with 7 units (largest cluster in the fleet) and 124h/yr outages.
2. **"How do you detect dying lead-acid batteries without SOH?"** Using 12V-normalized discharge voltage (`Vdsg <= 12.10V`, e.g., `SV-0005` & `SV-0020` at `11.81V`), Depth of Discharge (`p90 DoD > 50%`), and thermal stress (`34°C+`).
3. **"Why is `grid_export` zero on all 25 Solar Hybrids?"** None of the 25 `solar_hybrid` units are exporting surplus to BESCOM—causing afternoon curtailment (`53–104 hrs/yr` on 8 units) once LFP batteries hit 100% around 11 AM.
