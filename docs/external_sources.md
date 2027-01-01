# MeterWise Release 1.0 — External Data Sources

- **Task:** Confirm Open-Meteo and tariff order sources and record access dates
- **Completed by:** Vinukonda.G S Gangaadhar
- **Access Date:** 2026-12-31 (IST)
- **Project:** Palm Grove RWA (Sector 67, Gurugram) — 12-month window (2025-12-01 to 2026-11-30)

## 1. Weather Data (Open-Meteo)

- **Provider:** Open-Meteo Historical Weather API (free, no API key required)
- **Coordinates:** Sector 67, Gurugram (lat 28.39, lon 77.06)
- **Endpoint:** https://archive-api.open-meteo.com/v1/archive?latitude=28.39&longitude=77.06&start_date=2025-12-01&end_date=2026-11-30&daily=temperature_2m_max,temperature_2m_min,temperature_2m_mean&timezone=Asia%2FKolkata
- **Availability Check:** [Confirmed HTTP 200 / JSON returned]
- **Missing / Null Days:** [None / list dates]
- **Handling Rule:** Never edit downloaded public data manually.

## 2. Electricity Tariff Order

- **Authority / DISCOM:** HERC / DHBVN (Gurugram)
- **Applicable Category:** [Confirm residential / bulk domestic schedule from PDF]
- **Official URL:** [https://dhbvn.org.in/staticContent/saleregulation/salecircular/circular2026/SC_D_2026-06.pdf]
- **Access Date:** 2026-12-31 (IST)
- **Notes:** [Single-category assumption to confirm with client / BRD]
