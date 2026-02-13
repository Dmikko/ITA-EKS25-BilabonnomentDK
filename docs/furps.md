# FURPS

Denne oversigt adskiller funktionelle krav fra ikke-funktionelle (quality) krav.

**Funktionelle krav**
- Oprette nye lejeaftaler (DATAREG).
- Registrere skader og pris pr. fejl/mangel efter lejeperiode (SKADE).
- Vise relevante og aktuelle data til forretningsudvikling (FORRET) og ledelse (LEDELSE).
- Rollebaseret login og JWT-baseret adgangsstyring.
- API Gateway som single entrypoint til alle services.
- Streamlit-frontend i egen microservice.
- Integrere med simuleret RKI-check ved oprettelse af lejeaftale.
- Allokere bil fra flaaden ved oprettelse af lease.
- Oprette afhentning/reservation med lokation og statusflow.

**Ikke-funktionelle krav**
- Usability: Interne brugere skal kunne udfore registreringer hurtigt og uden mange manuelle trin.
- Reliability: Lejeaftaler og skader maa ikke gaa tabt; data skal gemmes transaktionelt i service-DB.
- Performance: Dashboard og lister skal vaere responsive under normal belastning.
- Security: JWT med rollebaseret adgang; gateway validerer tokens og blokkerer uautoriserede kald.
- Maintainability: Hver service har ansvar for egen database og eget API; dokumenteres i README.
- Portability: Systemet skal kunne startes/stoppes via `docker compose up` og `docker compose down`.
- Observability: `/health` endpoints pr. service til simpel driftsovervaagning.
