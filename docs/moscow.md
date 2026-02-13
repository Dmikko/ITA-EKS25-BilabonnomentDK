# MoSCoW

**Must have**
- Oprette lejeaftaler (DATAREG).
- Registrere skader og pris pr. skade (SKADE).
- Rollebaseret login med JWT.
- API Gateway til alle services.
- Streamlit-frontend i egen microservice.
- KPI-oversigt til FORRET og LEDELSE.
- Docker + docker compose til opstart/stop.

**Should have**
- Automatisk allokering af bil fra flaaden ved oprettelse af lease.
- RKI-check ved oprettelse af lease (simuleret).
- Afhentning/reservation med statusflow.
- Dashboard med centrale KPI'er i real-time (via reporting_service).

**Could have**
- Audit-log/versionshistorik for statusaendringer.
- Notifikationer ved kritiske skader eller manglende biler.
- Ekstra KPI'er og filtre pr. segment/lokation.

**Won't have (i MVP)**
- Avanceret prognoser/ML forecasting.
- Integreret fakturering og betaling.
- Ekstern SSO/OAuth eller refresh tokens.
