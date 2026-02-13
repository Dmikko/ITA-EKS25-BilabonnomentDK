# Kontekstmodel

Denne kontekstmodel viser systemets omverden, aktorer og eksterne afhaengigheder.

**Scope**
- Systemet: Bilabonnement.dk interne portal (microservice-arkitektur)
- Primaere brugere: Medarbejdere med rollebaseret adgang
- Eksterne afhaengigheder: Kundevendt website, RKI-kreditopslag (simuleret)

**Aktorer**
- Medarbejdere: `ADMIN`, `LEDELSE`, `FORRET`, `DATAREG`, `SKADE`
- Kunde (indirekte via kundevendt website)

**Eksterne systemer**
- Kundevendt website (leverer kunde- og aftaleinformation)
- RKI (kreditregister) som simuleres af `rki_service`
- Historiske data (Excel/CSV)

**Kontekstdiagram (C4 - Level 1)**
```mermaid
flowchart LR
    Customer[Potentiel lejer/kunde]
    FrontSite[Kundevendt website]
    Employees[Medarbejdere\n(ADMIN, LEDELSE, FORRET, DATAREG, SKADE)]
    Excel[Excel/CSV data]

    subgraph System[Bilabonnement.dk interne portal]
        Frontend[Streamlit Frontend]
        Gateway[API Gateway]
        subgraph Services[Microservices]
            Auth[auth_service]
            Lease[lease_service]
            Fleet[fleet_service]
            Reservation[reservation_service]
            Damage[damage_service]
            Reporting[reporting_service]
            RKI[rki_service]
        end
    end

    RKIExt[Eksternt RKI-system\n(simuleret)]

    Customer --> FrontSite
    FrontSite -->|kunde- og aftaledata| System
    Employees --> Frontend
    Frontend --> Gateway
    Gateway --> Auth
    Gateway --> Lease
    Gateway --> Fleet
    Gateway --> Reservation
    Gateway --> Damage
    Gateway --> Reporting
    Gateway --> RKI
    RKI -. "simuleret opslag" .-> RKIExt
    Excel -->|import/analysis| System
```

**Noter**
- Alle services har egne SQLite-databaser (ingen delt database).
- `reporting_service` er stateless og henter data via gateway.
