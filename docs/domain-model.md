# Domaenemodel (konceptuel)

Denne model viser de centrale forretningsentiteter og relationer.

```mermaid
classDiagram
    class Customer {
        +name
        +email
        +phone
        +cpr (optional)
    }

    class Lease {
        +start_date
        +end_date
        +status
        +monthly_price
        +rki_status
        +rki_score
    }

    class Vehicle {
        +model_name
        +status
        +delivery_location
    }

    class Reservation {
        +pickup_date
        +pickup_location
        +status
    }

    class Damage {
        +category
        +description
        +estimated_cost
        +status
    }

    class Employee {
        +username
        +role
    }

    class RkiCheck {
        +status
        +score
        +checked_at
    }

    Customer "1" --> "0..*" Lease
    Lease "1" --> "1" Vehicle
    Lease "0..1" --> "1" Reservation
    Lease "0..*" --> "0..*" Damage
    Lease "0..1" --> "1" RkiCheck
    Employee "1" --> "0..*" Lease : created_by
    Employee "1" --> "0..*" Damage : created_by
```

**Noter**
- Customer er en domaeentitet, men lagres i denne MVP som felter paa `Lease`.
- RkiCheck er en konceptuel entitet, lagret som felter paa `Lease`.
