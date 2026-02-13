# BPMN - Dataregistrering (Opret lejeaftale)

```mermaid
flowchart LR
    subgraph Kunde_og_Website[Kunde og kundevendt website]
        A([Start]) --> B[Vaelger bil, abonnement og afhentning]
        B --> C[Sender aftale- og kundedata]
    end

    subgraph Dataregistrering[Dataregistrering (medarbejder)]
        D[Opretter lease i intern portal]
    end

    subgraph System[Interne services]
        E[LeaseService opretter lease]
        F[RKI-check (rki_service)]
        G{RKI godkendt?}
        H[FleetService allokerer bil]
        I{Bil tilgaengelig?}
        J[ReservationService opretter afhentning]
        K([Slut: Lease aktiv + afhentning klar])
        L[Saet status: ON_HOLD/REJECTED]
        M[Saet status: WAITING_FOR_VEHICLE]
    end

    C --> D --> E --> F --> G
    G -- Ja --> H --> I
    G -- Nej --> L --> K
    I -- Ja --> J --> K
    I -- Nej --> M --> K
```

**Noter**
- RKI-check er simuleret i `rki_service`.
- Ved manglende bil kan lease blive staaende i ventestatus.
