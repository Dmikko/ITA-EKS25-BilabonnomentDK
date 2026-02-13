# BPMN - Skade og udbedring (Efter aflevering)

```mermaid
flowchart LR
    subgraph SkadeTeam[Skade og udbedring (medarbejder)]
        A([Start: Bil returneres]) --> B[Inspektion af bil]
        B --> C{Skade fundet?}
    end

    subgraph System[Interne services]
        D[DamageService registrerer skade]
        E[FleetService saetter bilstatus = DAMAGED]
        F[LeaseService saetter lease status = DAMAGED]
        G[LeaseService saetter lease status = COMPLETED]
        H[FleetService saetter bilstatus = AVAILABLE]
        I([Slut])
        J[Reparation udfoeres (udenfor system)]
        K[DamageService lukker skade]
    end

    C -- Nej --> G --> H --> I
    C -- Ja --> D --> E --> F --> J --> K --> H --> I
```

**Noter**
- Hvis der ikke findes skader, afsluttes lejen direkte.
- Reparation er et eksternt step, men registreres via statusaendringer.
