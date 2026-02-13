# Microservices og routes

**Service-opdeling (ansvar)**
- `auth_service`: Brugere, roller, login og JWT.
- `lease_service`: Oprettelse og styring af lejeaftaler.
- `fleet_service`: Flaadeoversigt og bilstatus (AVAILABLE/LEASED/DAMAGED/REPAIR).
- `reservation_service`: Afhentning og statusflow.
- `damage_service`: Skaderegistrering og omkostninger.
- `reporting_service`: KPI-beregning (stateless).
- `rki_service`: Simuleret kreditcheck.
- `gateway`: Single entrypoint, routing og adgangskontrol.
- `frontend` (Streamlit): Intern portal for medarbejdere.

**Arkitektur (komponentoverblik)**
```mermaid
flowchart LR
    Frontend[Streamlit Frontend] --> Gateway[API Gateway]
    Gateway --> Auth[auth_service]
    Gateway --> Lease[lease_service]
    Gateway --> Fleet[fleet_service]
    Gateway --> Reservation[reservation_service]
    Gateway --> Damage[damage_service]
    Gateway --> Reporting[reporting_service]
    Gateway --> RKI[rki_service]
```

**Gateway routes**
- `GET /health` - Health check for gateway.

- `POST /auth/login` - Login og JWT.
- `GET /auth/me` - Hent aktuel bruger.
- `GET /auth/users` - Liste over brugere.
- `POST /auth/users` - Opret bruger.
- `PATCH /auth/users/{id}/role` - Skift rolle.

- `GET /leases` - Liste over lejeaftaler.
- `GET /leases/{id}` - Hent specifik lejeaftale.
- `POST /leases` - Opret lejeaftale.
- `PATCH /leases/{id}/status` - Opdater lease status.
- `PATCH /leases/{id}/end` - Afslut lease (afgoer DAMAGED/COMPLETED).

- `GET /fleet/vehicles` - Liste over biler.
- `GET /fleet/vehicles/{id}` - Hent bil.
- `POST /fleet/vehicles/allocate` - Alloker AVAILABLE bil.
- `PUT /fleet/vehicles/{id}/status` - Opdater bilstatus.

- `GET /reservations` - Liste over afhentninger.
- `POST /reservations` - Opret afhentning.
- `PATCH /reservations/{id}/status` - Opdater afhentning.

- `GET /damages` - Liste over skader.
- `GET /damages/{id}` - Hent skade.
- `POST /damages` - Opret skade.
- `PATCH /damages/{id}/status` - Opdater skade status.

- `GET /reporting/kpi/overview` - KPI-data til dashboard.

- `POST /rki/check` - Simuleret kreditcheck.
