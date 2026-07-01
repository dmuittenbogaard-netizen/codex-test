# Domain Model

Het Domain Model beschrijft de taal waarmee Dimstar denkt. Het legt de kernbegrippen, relaties, levenscycli en regels vast die een maakbedrijf nodig heeft om klantvraag betrouwbaar om te zetten in geleverde waarde. Dit is geen datamodel, geen applicatieontwerp en geen schermspecificatie.

We bouwen dit vóór de database omdat technologie pas waardevol is wanneer de betekenis stabiel is. Een database kan tabellen wijzigen, een API kan endpoints hernoemen en een UX kan evolueren, maar de business moet één gedeelde taal houden. Het domeinmodel voorkomt dat afdelingen, modules en AI-agenten elk hun eigen interpretatie van dezelfde werkelijkheid maken.

Dit model vormt de basis van Dimstar omdat iedere toekomstige module dezelfde keten moet respecteren: Lead, Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service. Het model beschermt ketenbetrouwbaarheid, traceerbaarheid, revisiebeheer en expliciete overdracht.

## Structuur

- `concepts/`: afzonderlijke domeinconcepten met vaste opbouw.
- `relationships.md`: businessrelaties en Mermaid ER-diagrammen.
- `business_rules.md`: overkoepelende bedrijfsregels.
- `lifecycle.md`: levenscycli van hoofdobjecten.
- `ubiquitous_language.md`: woordenboek met eenduidige begrippen.
- `naming_conventions.md`: richtlijnen voor naamgeving per context.
- `future_extensions.md`: toekomstige domeinen die op dit fundament kunnen aansluiten.
