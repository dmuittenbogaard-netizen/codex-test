# Project

## Definitie

**Vastgesteld ontwerpbesluit:** Project is binnen Dimstar de operationele uitvoeringseenheid binnen een Opdracht. Een Project bereidt, plant, organiseert, bewaakt en levert een afgebakend deel van de klantverplichting op. De officiële Domain Review staat in `/docs/10_domain_model/domain_reviews/project.md` en is leidend voor verdere detaillering.

Project bestaat omdat Opdracht en uitvoering verschillende verantwoordelijkheden hebben. De Opdracht is commercieel en contractueel; Project is operationeel. Project bewaakt planning, voortgang, werkorders, documenten, afwijkingen, kwaliteitscontroles, vrijgaven en operationele verantwoordelijkheid zonder de commerciële baseline van de Opdracht te wijzigen.

## Business Value

Project maakt uitvoering bestuurbaar. Het voorkomt dat de Opdracht te zwaar wordt met operationele details en maakt zichtbaar welk deel van de klantverplichting wordt uitgevoerd, wie verantwoordelijk is, welke werkorders openstaan, welke documenten actueel zijn, welke klantstandaarden gelden en welke risico's besluitvorming vragen.

## Levenscyclus

Een Project ontstaat voor MVP standaard bij iedere Opdracht die operationeel wordt uitgevoerd. Het kan ook handmatig ontstaan bij meerdere uitvoeringsdelen, technische splitsing, locatie-, discipline-, productgroep- of leveringssplitsing, Meerwerk met operationele impact of een expliciet intern Project.

**Fasen:** Concept, Aangemaakt vanuit Opdracht, In voorbereiding, In engineering, In werkvoorbereiding, Gepland, In uitvoering, In kwaliteitscontrole, Gereed voor levering, Opgeleverd, Afgesloten, Gearchiveerd.

**Statussen:** Concept, Actief, Wacht op informatie, Wacht op materiaal, Wacht op klant, Geblokkeerd, Vertraagd, Gereed voor volgende stap, Afgerond, Gearchiveerd.

**Vastgesteld ontwerpbesluit:** fase en status blijven gescheiden. Fase beschrijft de operationele positie; status beschrijft de toestand, blokkade of bestuurlijke conditie.

## Eigenschappen

- Projectidentiteit en herkenbare businessnaam.
- Bovenliggende Opdracht, tenzij expliciet intern gemarkeerd.
- Operationele scope en afbakening.
- Projectfase en projectstatus.
- Operationeel verantwoordelijke rol of gebruiker.
- Relatie met Subprojecten en Werkorders.
- Geldende Klantstandaarden via Opdracht.
- Actuele documenten, revisies en vrijgaven.
- Open afwijkingen, risico's, blokkades en Meerwerk.
- Planning, voortgang en oplevercontext.

## Relaties

Project hangt functioneel samen met Opdracht, Subproject, Werkorder, Planning, Capaciteit, Document, Revisie, Vrijgave, Afwijking, Meerwerk, Kwaliteitscontrole, Levering, Gebruiker, Klantstandaard, Organisatie en Vestiging.

**Vastgesteld ontwerpbesluit:** Werkorders hangen onder Project of Subproject. Een Subproject is geen apart domeinconcept, maar een Project met een bovenliggend Project. Meerwerk en afwijkingen op Projectniveau blijven herleidbaar naar de Opdracht.

## Business Rules

- Een Project hoort altijd bij precies één Opdracht, tenzij het expliciet als intern Project is gemarkeerd.
- Een Opdracht heeft minimaal één Project voor operationele uitvoering.
- Een Project kan meerdere Werkorders bevatten.
- Een Project kan meerdere Subprojecten bevatten.
- Een Subproject hoort altijd bij precies één bovenliggend Project.
- Voor MVP ondersteunt Dimstar één hoofdprojectniveau en optioneel één subprojectniveau.
- Een Project mag de commerciële baseline van de Opdracht niet wijzigen.
- Een Project erft relevante Klantstandaarden via de Opdracht.
- Projectspecifieke afwijkingen van Klantstandaarden moeten expliciet worden vastgelegd.
- Meerwerk op Projectniveau moet herleidbaar zijn naar Project en Opdracht.
- Werkorders mogen de Projectscope niet wijzigen zonder Meerwerk, afwijking of expliciet besluit.
- Projecten mogen niet fysiek worden verwijderd zodra er uitvoering, documenten, afwijkingen of vrijgaven aan gekoppeld zijn.
- Projectvoortgang wordt afgeleid uit onderliggende Werkorders, vrijgaven, afwijkingen, kwaliteitscontroles en leveringen.

## Gebruikers

Belangrijke rollen zijn Accountmanager, Engineer, Werkvoorbereider, Planner, Productieleider, Operator, Kwaliteitsmedewerker, Logistiek, Financiële administratie, Service en Directeur. Iedere rol bekijkt hetzelfde Project vanuit een andere beslissing: klantafspraak, techniek, uitvoerbaarheid, planning, uitvoering, kwaliteit, levering, facturatie, nazorg of escalatie.

## UX

Gebruikers moeten bij het openen van een Project direct begrijpen wat wordt uitgevoerd, voor welke Opdracht, wie verantwoordelijk is, welke fase en status gelden, welke werkorders openstaan, welke documenten actueel zijn, welke klantstandaarden gelden, welke afwijkingen en Meerwerk openstaan, wat de planning is en wat risico loopt. Dit is een businessvereiste, geen schermontwerp.

## AI

AI kan Project ondersteunen met projectsamenvattingen, risicosignalering, detectie van ontbrekende informatie, voortgangsvoorspelling, clustering van afwijkingen, controle op klantstandaarden, Meerwerk-signalering, planning-impactanalyse, documentstatusbewaking en conceptrapportages.

**Vastgesteld ontwerpbesluit:** AI adviseert en signaleert, maar wijzigt geen kritieke status, fase, vrijgave, commerciële grondslag of klantbindende afspraak zonder menselijke controle.

## Toekomst

**Voorlopige aanname:** Project is waarschijnlijk een operationele Aggregate Root onder Opdracht. Werkordergroep blijft voorlopig een ordeningsconcept binnen Project of Subproject totdat product/domain ownership bepaalt of het een formeel domeinconcept wordt.

**Open vraag:** wanneer is een Subproject verplicht, welke project-KPI's zijn MVP en hoe worden projectbudget en projectmarge precies bepaald?

## Design Authority Reference

**Gerelateerde documenten:** `/docs/00_governance/decision_log.md`, `/docs/10_domain_model/domain_reviews/project.md`, `/docs/10_domain_model/domain_reviews/project_vs_opdracht.md`, `/docs/10_domain_model/domain_reviews/opdracht.md`, `/docs/10_domain_model/relationships.md`, `/docs/10_domain_model/business_rules.md`, `/docs/10_domain_model/lifecycle.md`, `/docs/10_domain_model/ubiquitous_language.md`.

**Gerelateerde concepten:** Opdracht, Subproject, Werkorder, Werkordergroep, Meerwerk, Document, Planning, Capaciteit, Kwaliteitscontrole, Afwijking, Vrijgave, Revisie, Levering, Klantstandaard, Organisatie, Vestiging en Gebruiker.

**Gerelateerde Value Stream stappen:** Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service.

**Status:** Draft.
