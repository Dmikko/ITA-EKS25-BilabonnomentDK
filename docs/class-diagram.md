# Klassediagram (teknisk)

Dette diagram matcher de konkrete datamodeller i microservices (SQLite).

```mermaid
classDiagram
    class User {
        +id: int
        +username: string
        +password_hash: string
        +email: string
        +role: string
        +is_active: int
        +created_at: string
    }

    class Lease {
        +id: int
        +customer_name: string
        +customer_cpr: string
        +customer_email: string
        +customer_phone: string
        +car_model: string
        +car_segment: string
        +car_registration: string
        +start_date: string
        +end_date: string
        +monthly_price: float
        +status: string
        +vehicle_id: int
        +rki_status: string
        +rki_score: float
        +rki_checked_at: string
        +created_by_user_id: int
        +created_at: string
        +updated_at: string
    }

    class Vehicle {
        +id: int
        +purchase_date: string
        +subscription_start: string
        +subscription_end: string
        +model_name: string
        +purchase_price: float
        +fuel_type: string
        +odometer_start: int
        +subscription_km: int
        +contract_km: int
        +subscription_months: int
        +monthly_price: float
        +delivery_location: string
        +subscription_years: float
        +status: string
        +current_lease_id: int
        +updated_at: string
    }

    class Reservation {
        +id: int
        +lease_id: int
        +pickup_date: string
        +pickup_location: string
        +status: string
        +created_at: string
        +updated_at: string
        +actual_pickup_at: string
    }

    class Damage {
        +id: int
        +lease_id: int
        +vehicle_id: int
        +category: string
        +description: string
        +estimated_cost: float
        +detected_at: string
        +status: string
        +created_by_user_id: int
    }

    Lease "0..*" --> "1" User : created_by_user_id
    Damage "0..*" --> "1" User : created_by_user_id
    Lease "0..1" --> "1" Vehicle : vehicle_id
    Reservation "0..*" --> "1" Lease : lease_id
    Damage "0..*" --> "1" Lease : lease_id
    Damage "0..*" --> "0..1" Vehicle : vehicle_id
```
