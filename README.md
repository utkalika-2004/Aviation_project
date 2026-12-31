# Project 05: Aviation & Transportation Analytics

Internship project analyzing U.S. domestic flight delays, cancellations, and airline/airport on-time performance using **2025 Bureau of Transportation Statistics (BTS)** data (`7,001,619` scheduled flights). Prepared for **Bleep Education**.

## Dataset
- **Source:** U.S. Bureau of Transportation Statistics (BTS) - Reporting Carrier On-Time Performance (`https://www.bts.gov/`)
- **Date Range:** `2025-01-01` to `2025-12-31` (all 12 months of 2025)
- **Files in `data/`:**
  - `flights.csv` (`7,001,619` flights, `41` columns)
  - `airlines.csv` (airline code lookup)
  - `airports.csv` (airport code lookup)
  - `cancellation_codes.csv` (`A`: Carrier, `B`: Weather, `C`: National Air System, `D`: Security)

## Metric Definitions
All metrics follow the standard BTS / DOT 15-minute rule:
- **On-Time Flight:** Non-cancelled, non-diverted flight with `ArrDelay < 15` minutes. On-Time Rate (`OTP %`) = On-Time / Completed Flights (`77.69%` in 2025; `76.34%` of all scheduled flights).
- **Delayed Arrival:** Non-cancelled, non-diverted flight with `ArrDelay >= 15` minutes (`22.31%` of completed flights).
- **Delayed Departure:** Non-cancelled flight with `DepDelay >= 15` minutes (`21.73%` of departed flights; analyzed separately from arrival delay).
- **Cancelled Flight:** `Cancelled == 1` (`102,876` flights, `1.47%` of scheduled flights).
- **Minimum Volume Filters:** Airports `>= 10,000` flights (Q1), routes `>= 1,000` completed flights (Q5), cancellation routes `>= 500` scheduled flights (Q6), and airline + origin pairs `>= 1,000` scheduled flights (Q6).

## Folder Structure

```text
Aviation_Analytics_Project/
├── data/
│   ├── flights.csv
│   ├── airlines.csv
│   ├── airports.csv
│   └── cancellation_codes.csv
├── notebooks/
│   └── aviation_analysis.ipynb
├── src/
│   ├── analysis.py
│   └── generate_report.py
├── visualizations/
│   ├── 01_airport_delays.png
│   ├── 02_airline_otp.png
│   ├── 03_delay_causes.png
│   ├── 04_temporal_delays.png
│   ├── 05_route_delay_rates.png
│   └── 06_cancellations.png
├── report/
│   └── Aviation_Analytics_Report.pdf
└── README.md
```

## Key Findings
1. **Airports (Q1):** `DFW` (`87,794` delayed departures, `28.58%`), `DEN` (`80,611`), `ORD` (`80,485`), and `ATL` (`72,953`) have the largest delay volume. By rate (`>= 10k` flights), `SFB` (`28.71%` dep / `36.30%` arr), `DFW` (`28.58%` dep), `DCA` (`28.36%` arr), and `EWR` (`27.22%` arr) rank highest.
2. **Airlines (Q2):** `Hawaiian Airlines (HA)` leads overall at `82.72%` OTP, and `Delta Air Lines (DL)` leads major carriers at `80.21%` OTP on `1.03M` flights. `Southwest (WN)` flew the most flights (`1.39M`) with `78.60%` OTP and a `0.85%` cancel rate. `Frontier (F9)` (`72.09%`) and `PSA Airlines (OH)` (`72.47%`, `4.58%` cancel rate) performed worst.
3. **Delay Causes (Q3):** Out of `111.93M` delay minutes, **Late Aircraft (`39.19%`)** and **Carrier (`32.45%`)** make up `71.64%` of all delay time, ahead of **NAS (`21.87%`)**, **Weather (`6.35%`)**, and **Security (`0.14%`)**.
4. **Time Patterns (Q4):** Delays peak in summer (**July `28.89%`**, **June `28.26%`**) and **December (`26.77%`)**, and on **Sundays (`26.36%`)**. Early `05:00` departures have an `8.85%` arrival delay rate, rising to `32.58%` at `19:00` (`38.0%` on Sunday evenings).
5. **Worst Routes (Q5):** Among routes with `>= 1,000` flights, `DCA -> HPN` (`39.52%`), `DFW -> MSN` (`37.93%`), `ASE -> DFW` (`37.37%`, `32.44m` mean delay), and `HPN -> DCA` (`37.10%`) have the highest delay rates.
6. **Cancellations (Q6):** **Weather (`B`)** drives `61.63%` (`63,404`) of all cancellations. `EWR -> SYR` (`8.69%`) and `AVL -> DCA` (`8.55%`) lead route cancellation rates (`>= 500` flights), while `PSA Airlines (OH)` leads all top 12 airline + origin rates (`OH @ TUL: 8.23%`, `OH @ DCA: 6.59%` / `2,752` cancelled), and `AA @ DFW` (`4,486`) has the highest total count.

## How to Run
```bash
# Run analysis & generate charts
python Aviation_Analytics_Project/src/analysis.py

# Execute notebook
python -m nbconvert --to notebook --execute --inplace Aviation_Analytics_Project/notebooks/aviation_analysis.ipynb

# Rebuild PDF report (pass summary JSON)
python Aviation_Analytics_Project/src/generate_report.py metrics_summary.json
```
