# KPI'er til dashboard (FORRET og LEDELSE)

Denne liste matcher eksisterende `reporting_service` og kan bruges direkte i Tableau eller Streamlit.

**Kerne-KPI'er**
- Aktive leases (antal med status `ACTIVE`).
- Omsaetning pr. maaned (sum af `monthly_price` grupperet pr. `YYYY-MM`).
- Afsluttede leases med skader (COMPLETED + mindst 1 skade).
- Gennemsnitlig skadesomkostning.
- Top bilmodeller (top 3).

**Flaade-KPI'er**
- Antal biler pr. status (AVAILABLE, LEASED, DAMAGED, REPAIR).
- Biler pr. model (til kapacitetsplanlaegning).

**Afhentning**
- Afhentninger i dag.
- Afhentninger naeste 7 dage.
- Kommende afhentninger (liste).

**Leases der udloebet snart**
- Antal leases der udloebet inden for 30 dage.
- Liste over leases med `days_to_end`.

**Skader**
- Antal aabne skader.
- Total estimeret skadesomkostning for aabne skader.
- Seneste 5 aabne skader.

**Datakilder**
- Leases: `lease_service` (via gateway `/leases`).
- Damages: `damage_service` (via gateway `/damages`).
- Fleet: `fleet_service` (via gateway `/fleet/vehicles`).
- Reservations: `reservation_service` (via gateway `/reservations`).
