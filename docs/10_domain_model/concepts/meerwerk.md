# Meerwerk

## Definitie

Meerwerk is extra scope, kosten of tijd buiten de geaccepteerde commerciële baseline van een Opdracht. Meerwerk kan ontstaan op Opdrachtniveau of Projectniveau, maar blijft altijd herleidbaar naar de oorspronkelijke Opdracht.

## Business Value

Meerwerk maakt zichtbaar wanneer uitvoering, klantwens, technische wijziging of kwaliteits- en documentatie-eis buiten de bestaande afspraak valt. Het voorkomt dat Werkorders ongemerkt commerciële scope wijzigen en maakt facturatie, besluitvorming en nacalculatie traceerbaar.

## Levenscyclus

Gesignaleerd → Beoordeeld → Commercieel afgestemd → Goedgekeurd of Afgewezen → Operationeel verwerkt → Gefactureerd of bewust afgeboekt → Historisch.

## Eigenschappen

- Herleidbare Opdracht.
- Eventueel betrokken Project, Subproject of Werkorder.
- Oorzaak, beschrijving en impact op scope, tijd, kosten, kwaliteit, levering of documentatie.
- Besluitstatus en verantwoordelijke rol.
- Commerciële grondslag en bewijs.
- Operationele vervolgacties.

## Relaties

Meerwerk hoort altijd bij een Opdracht. Het kan daarnaast ontstaan vanuit een Project, Subproject of Werkorder. Meerwerk met operationele impact kan leiden tot extra Projecten, Subprojecten of Werkorders.

## Business Rules

- Meerwerk moet altijd herleidbaar zijn naar een Opdracht.
- Meerwerk op Projectniveau moet ook herleidbaar blijven naar de bovenliggende Opdracht.
- Een Werkorder mag geen commerciële scope wijzigen zonder Meerwerk of expliciet besluit.
- Meerwerk mag pas facturabel worden wanneer er een aantoonbare commerciële grondslag is.
- Meerwerk met operationele impact moet zichtbaar zijn voor Project, Planning, Werkvoorbereiding, Productie, Kwaliteit, Levering en Finance.

## Gebruikers

Sales, Accountmanager, Projectverantwoordelijke, Werkvoorbereider, Planner, Productieleider, Kwaliteitsmedewerker, Logistiek, Finance en Directeur gebruiken Meerwerk om wijziging, uitvoering en facturatie op elkaar aan te sluiten.

## UX

Gebruikers moeten kunnen zien waar Meerwerk is ontstaan, welke Opdracht de commerciële referentie is, welke operationele objecten geraakt worden en welke besluitstatus geldt. Dit is een businessvereiste, geen UI-ontwerp.

## AI

AI kan potentiële meerwerksituaties signaleren en impact samenvatten, maar mag Meerwerk niet zelfstandig goedkeuren, facturabel maken of operationele scope wijzigen.

## Toekomst

Open uitwerking is nodig voor drempelwaarden, standaardgoedkeuringen, koppeling met facturatiemijlpalen en rapportage over oorzaken van Meerwerk.

## Design Authority Reference

**Gerelateerde documenten:** `/docs/10_domain_model/domain_reviews/project_vs_opdracht.md`, `/docs/10_domain_model/domain_reviews/opdracht.md`, `/docs/10_domain_model/business_rules.md`, `/docs/10_domain_model/relationships.md`.

**Status:** Foundation met vastgesteld ontwerpbesluit.
