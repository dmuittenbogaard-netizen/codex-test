# Opdracht

## Definitie

Een Opdracht is binnen Dimstar de formeel geaccepteerde klantverplichting om één of meerdere producten, diensten of projectresultaten te leveren onder afgesproken commerciële, technische, logistieke en financiële voorwaarden. De Opdracht vormt de brug tussen het commerciële proces en de operationele uitvoering.

De Opdracht ontstaat niet door een losse klantvraag, maar door een aantoonbaar acceptatiebesluit. Dat besluit kan voortkomen uit een geaccepteerde offerte, klantorder, getekend contract, interne acceptatie of concrete afroep onder een raamovereenkomst.

## Business Value

Opdracht vertegenwoordigt bestuurbaarheid, overdraagbaarheid en traceerbaarheid in de keten. Zij bewaart de commerciële baseline van scope, prijs, levertijd en voorwaarden, en geeft Engineering, Werkvoorbereiding, Planning, Inkoop, Productie, Kwaliteit, Levering, Facturatie en Service één gedeelde context voor uitvoering en besluitvorming.

## Domain Review

De officiële Domain Review voor dit concept staat in `/docs/10_domain_model/domain_reviews/opdracht.md`. Die review is leidend voor definitie, lifecycle, fase/status-scheiding, hoofdrelaties, businessregels, aggregate root-analyse, ontwerpbesluiten en open ontwerpvragen rond Opdracht.

## Levenscyclus

Een Opdracht beweegt van commerciële acceptatie naar operationele uitvoering, financiële afhandeling, eventuele service en archivering. Operationele afronding, financiële afronding en service-afronding zijn verschillende momenten en mogen niet worden samengevoegd.

**Fases:** Offerte geaccepteerd, Engineering, Werkvoorbereiding, Planning, Productie, Kwaliteit, Levering, Facturatie, Service, Afgesloten.

**Statussen:** Concept, Actief, Wacht op klant, Wacht op leverancier, Geblokkeerd, Vertraagd, Gereed voor volgende stap, Afgerond, Gearchiveerd.

Fase beschrijft waar de Opdracht zich in de Value Stream bevindt. Status beschrijft de toestand van de Opdracht. Deze twee mogen nooit dezelfde betekenis dragen.

## Eigenschappen

- Identiteit en herkenbare businessnaam.
- Precies één Klant.
- Acceptatiebesluit en bron van acceptatie.
- Commerciële baseline: scope, prijs, levertijd en voorwaarden.
- Eigenaar of verantwoordelijke rol.
- Actuele fase en actuele status.
- Relevante datum, prioriteit en besluitcontext.
- Afhankelijkheden, risico's en blokkades.
- Versie-, revisie- of wijzigingsinformatie waar de betekenis kan veranderen.
- Bewijsstukken, opmerkingen en leerpunten.

## Relaties

Opdracht hangt functioneel samen met Klant, Contactpersoon, Offerte, Calculatie, Project, Werkorder, Planning, Inkooporder, Document, Revisie, Vrijgave, Afwijking, Meerwerk, Levering, Factuur, Service, Gebruiker, Organisatie en Vestiging.

De Opdracht is het anker voor herleidbaarheid, maar is niet de eigenaar van alle operationele details. Bewerkingen, normtijden, voorraadmutaties, certificaten, machinebezetting en servicehandelingen horen primair bij de daarvoor bedoelde uitvoerings- of bewijsconcepten.

## Business Rules

- Een Opdracht moet altijd gekoppeld zijn aan precies één Klant.
- Een Opdracht mag alleen ontstaan uit een aantoonbaar acceptatiebesluit.
- Een Opdracht mag niet fysiek worden verwijderd.
- Scope, prijs, levertijd en voorwaarden vormen samen de commerciële baseline.
- Historische commerciële afspraken mogen niet stilzwijgend worden overschreven.
- Wijzigingen na acceptatie moeten als wijziging, revisie, afwijking of meerwerk traceerbaar zijn.
- Een Opdracht mag meerdere Werkorders, Facturen, Documenten, Leveringen en Servicecases hebben.
- Meerwerk moet altijd herleidbaar zijn naar een Opdracht.
- Afwijkingen moeten altijd herleidbaar zijn naar een Opdracht of uitvoeringsobject binnen de Opdracht.
- Een Opdracht kan operationeel afgerond zijn terwijl service nog actief is.
- Een Opdracht kan financieel afgerond zijn terwijl garantie of nazorg nog loopt.
- Fase en status moeten gescheiden worden beheerd.
- AI mag adviseren en signaleren, maar geen bedrijfskritische fase-, status-, vrijgave- of financiële wijziging zelfstandig uitvoeren.

## Aggregate Root

Voorlopige aanname: Opdracht is een centrale Aggregate Root voor de geaccepteerde klantverplichting. De Opdracht bewaakt identiteit, acceptatie, commerciële baseline, lifecycle, fase/status, sluiting en herleidbaarheid. Werkorders, Projecten, Facturen, Leveringen, Servicecases, Inkooporders, Planning, Productie, Voorraad en Kwaliteitscontroles blijven in beginsel eigen aggregates of uitvoeringsconcepten met een referentie naar de Opdracht.

## Gebruikers

Relevante rollen zijn Sales, Accountmanager, Calculator, Engineer, Werkvoorbereider, Planner, Inkoper, Magazijnmedewerker, Productieleider, Operator, Kwaliteitsmedewerker, Logistiek, Financiële administratie, Servicemonteur en Directeur.

## UX

Gebruikers moeten bij het openen van een Opdracht direct begrijpen wat de Opdracht is, voor welke Klant zij geldt, waar zij in de Value Stream staat, welke status of blokkade speelt, wie verantwoordelijk is, wat nu moet gebeuren, wat financieel belangrijk is, welke documenten actueel zijn, welke acties openstaan en wat recent is gewijzigd. Dit is een businessvereiste voor besluitvorming, geen schermontwerp.

## AI

AI kan Opdracht ondersteunen door samen te vatten, ontbrekende informatie te signaleren, risico's te prioriteren, afwijkingen te verklaren, voortgang te voorspellen, meerwerk te herkennen, documenten te analyseren, statusrapportages te genereren en klantcommunicatie voor te bereiden. AI mag de businessbetekenis van een Opdracht niet zelfstandig wijzigen zonder traceerbaar besluit.

## Toekomst

Belangrijke open vragen zijn de precieze verhouding tussen Project en Opdracht, de behandeling van raamorders en afroepen, de definitieve financiële sluitingscriteria, de omgang met doorlopende servicecontracten en de fasen en statussen die in MVP nodig zijn.

## Design Authority Reference

**Gerelateerde documenten:** `/docs/10_domain_model/domain_reviews/opdracht.md`, `/docs/10_domain_model/relationships.md`, `/docs/10_domain_model/business_rules.md`, `/docs/10_domain_model/lifecycle.md`, `/docs/10_domain_model/ubiquitous_language.md`, `/docs/02_business_architecture/business_processes.md`, `/docs/02_business_architecture/roles.md`, `/docs/02_business_architecture/personas.md`, `/docs/02_business_architecture/company_day.md`.

**Gerelateerde processen:** Lead, aanvraagbeoordeling, calculatie, offerte, orderacceptatie, engineering, werkvoorbereiding, planning, inkoop, productie, kwaliteit, levering, facturatie en service.

**Gerelateerde Value Stream stappen:** Lead, Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service.

**Gerelateerde modules:** relatiebeheer, offerte, calculatie, orderbeheer, engineering, werkvoorbereiding, planning, inkoop, magazijn, productie, kwaliteit, logistiek, finance en service.

**Status:** Foundation met Domain Review in draft.

## Aanvulling: Opdracht, Project en Klantstandaard

- **Vastgesteld ontwerpbesluit:** de Opdracht is het commerciële en contractuele anker.
- **Vastgesteld ontwerpbesluit:** een Opdracht hoort altijd bij precies één Klant.
- **Vastgesteld ontwerpbesluit:** een Opdracht bevat één of meerdere Projecten zodra operationele uitvoering moet worden bestuurd.
- **Vastgesteld ontwerpbesluit:** een Opdracht erft standaard de actieve Klantstandaarden van de Klant.
- **Vastgesteld ontwerpbesluit:** Projecten mogen de commerciële baseline van de Opdracht niet overschrijven.
- **Vastgesteld ontwerpbesluit:** Meerwerk kan onder een Opdracht of onder een Project ontstaan, maar blijft altijd herleidbaar naar de Opdracht.
- **Voorlopige aanname:** eenvoudige Opdrachten kunnen met één operationeel Project worden uitgevoerd.
- **Open vraag:** welke minimale acceptatie is vereist voordat Meerwerk aan de commerciële baseline wordt toegevoegd?

Zie ook `/docs/10_domain_model/domain_reviews/project_vs_opdracht.md`.
