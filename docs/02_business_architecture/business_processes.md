---
title: Business Processes
status: draft
owner: Dimstar
last_updated: 2026-06-30
version: 0.3
---

# Business Processes

## Design Authority Reference

**Gerelateerde documenten**

- `/docs/00_governance/north_star.md`
- `/docs/00_governance/design_principles.md`
- `/docs/00_governance/decision_log.md`
- `/docs/01_foundation/philosophy.md`
- `/docs/01_foundation/value_stream.md`

**Gerelateerde modules**

- Relatiebeheer en leadregistratie
- Offerte en calculatie
- Engineering en stuklijsten
- Werkvoorbereiding en productieorders
- Planning en capaciteit
- Inkoop en voorraad
- Productieregistratie
- Kwaliteit
- Logistiek en levering
- Financiële afhandeling
- Service en nazorg

**Gerelateerde rollen**

Directeur, Sales, Accountmanager, Calculator, Engineer, Werkvoorbereider, Planner, Inkoper, Magazijnmedewerker, Productieleider, Operator, Kwaliteitsmedewerker, Logistiek, Servicemonteur en Financiële administratie.

**Gerelateerde Value Stream stappen**

Lead, Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service.

**Gerelateerde ADR's**

- ADR's over procesgrenzen, eigenaarschap van bedrijfsobjecten en gegevenskwaliteit in `/docs/00_governance/decision_log.md`.

**Status**

Draft. Dit document beschrijft de business architecture als richtinggevend kader voor procesontwerp, UX en implementatiekeuzes.

## Doel van dit document

Een maakbedrijf bestaat omdat klanten een fysiek resultaat nodig hebben: een onderdeel, machine, module, installatie, reparatie of complete oplossing. Dat resultaat ontstaat niet door één afdeling, maar door een keten van commerciële, technische, logistieke, financiële en uitvoerende beslissingen. Dit document beschrijft die keten vanuit het bedrijf zelf. Dimstar is de implementatie van deze bedrijfsarchitectuur; de software volgt de manier waarop waarde door het bedrijf stroomt.

## Wat is een maakbedrijf?

Een maakbedrijf zet klantvraag, kennis, materiaal, capaciteit en arbeid om in een tastbaar product. De kern is beheersing van onzekerheid. Bij binnenkomst is de vraag vaak nog onvolledig: specificaties ontbreken, levertijden zijn krap, materiaalprijzen veranderen, tekeningen zijn niet vrijgegeven of productiecapaciteit is al bezet. Het bedrijf verdient geld wanneer het deze onzekerheid omzet in betrouwbare afspraken en uitvoerbare orders.

Daarom is een maakbedrijf tegelijk:

- een commercieel systeem dat klantvraag vertaalt naar opdrachten;
- een technisch systeem dat eisen vertaalt naar maakbare oplossingen;
- een operationeel systeem dat mensen, machines, materialen en tijd organiseert;
- een financieel systeem dat marge, onderhanden werk, facturatie en cashflow bewaakt;
- een lerend systeem dat afwijkingen gebruikt om toekomstige opdrachten beter te beheersen.

## Typen maakbedrijven

### Engineer To Order

Bij Engineer To Order wordt het product grotendeels ontworpen nadat de klantvraag bekend is. De waarde ligt in engineeringvermogen, klantkennis en projectbeheersing. Offertes bevatten aannames en risico's omdat specificaties nog kunnen ontwikkelen. Planning en inkoop zijn afhankelijk van technische vrijgave.

### Make To Order

Bij Make To Order is het product bekend, maar productie start pas na klantorder. De waarde ligt in leverbetrouwbaarheid, capaciteitstoewijzing en kostenbeheersing. Engineering is beperkt of afwezig; werkvoorbereiding, planning en materiaalbeschikbaarheid zijn bepalend.

### Configure To Order

Bij Configure To Order stelt de klant een product samen uit vooraf gedefinieerde opties. De waarde ligt in configuratieregels, foutloze vertaling naar stuklijst en snelle orderdoorloop. Onzekerheid verschuift van engineering naar configuratiebeheer.

### Assemble To Order

Bij Assemble To Order zijn componenten of modules op voorraad en wordt de eindassemblage pas na order uitgevoerd. De waarde ligt in voorraadpositie, modulaire opbouw en korte levertijd. Het bedrijf moet componentbeschikbaarheid en assemblagecapaciteit nauw verbinden.

### Make To Stock

Bij Make To Stock wordt geproduceerd op basis van prognose of minimumvoorraad. De klantorder vraagt vooral uitlevering. De waarde ligt in voorraadbetrouwbaarheid, vraagvoorspelling en lage kostprijs. Het risico verschuift naar incourante voorraad en kapitaalbeslag.

## Verschillen en overeenkomsten

De typen verschillen in het moment waarop klantvraag, ontwerp, materiaal en productie aan elkaar worden gekoppeld. ETO koppelt vroeg aan klantspecificatie en laat veel onzekerheid toe. MTS koppelt laat aan de klantorder en vraagt juist voorspelbaarheid. CTO en ATO zitten ertussen: variatie is toegestaan, maar binnen beheerste grenzen.

De overeenkomsten zijn belangrijker voor de bedrijfsarchitectuur. Elk maakbedrijf moet kunnen bepalen wat de klant vraagt, wat is beloofd, wat technisch nodig is, welke materialen beschikbaar zijn, welke capaciteit nodig is, wat geproduceerd is, wat voldoet, wat geleverd is en wat gefactureerd mag worden. Deze universele processen vormen de basis van Dimstar.

## Universele processen

Universeel zijn de processen die de keten bestuurbaar maken:

1. Markt- en klantvraag herkennen.
2. Vraag kwalificeren en vertalen naar een aanbod.
3. Order accepteren met expliciete afspraken.
4. Technische definitie vastleggen.
5. Productie uitvoerbaar maken.
6. Capaciteit en materiaal plannen.
7. Materialen inkopen, ontvangen en beheren.
8. Productie uitvoeren en registreren.
9. Kwaliteit aantonen.
10. Leveren en financieel afsluiten.
11. Service, afwijkingen en leerpunten terugvoeren.

## De volledige bedrijfsketen

### 1. Markt, lead en klantvraag

**Doel**: signaleren van concrete klantbehoefte en bepalen of deze past bij het bedrijf.

**Business value**: voorkomt dat tijd wordt besteed aan aanvragen zonder strategische, technische of financiële fit.

**Eigenaar**: Sales of Accountmanager.

**Input**: telefoongesprek, e-mail, bestek, tekening, herhaalvraag, serviceverzoek of aanbesteding.

**Output**: gekwalificeerde lead met klant, behoefte, urgentie, kanswaarde en vervolgstap.

**Afhankelijkheden**: klantgegevens, historie, commerciële strategie en beschikbare commerciële capaciteit.

**Relatie met Value Stream**: start de stap Lead en bepaalt of Offer mag starten.

### 2. Intake en kwalificatie

**Doel**: vaststellen wat de klant werkelijk nodig heeft, wat nog onbekend is en welke risico's zichtbaar zijn.

**Business value**: maakt onzekerheid bespreekbaar voordat er kosten worden gemaakt in calculatie of engineering.

**Eigenaar**: Accountmanager, met ondersteuning van Calculator of Engineer.

**Input**: klantvraag, tekeningen, normen, verwachte aantallen, gewenste leverdatum en contractvoorwaarden.

**Output**: intakebesluit, ontbrekende informatie, risico-inschatting en calculatieopdracht.

**Afhankelijkheden**: technische beschikbaarheid, klantprioriteit en commerciële beslisregels.

**Relatie met Value Stream**: verbindt Lead met Offer.

### 3. Calculatie en offerte

**Doel**: een betrouwbare commerciële belofte formuleren over prijs, scope, levertijd en voorwaarden.

**Business value**: bepaalt marge en risicoprofiel voordat het bedrijf zich committeert.

**Eigenaar**: Calculator.

**Input**: intake, technische aannames, stuklijstindicatie, bewerkingsstappen, materiaalkosten, uitbesteding, capaciteit en gewenste marge.

**Output**: offerte, calculatiebasis, aannames, geldigheid, levertijd en afwijkingen op de aanvraag.

**Afhankelijkheden**: actuele kostprijzen, leveranciersinformatie, normtijden, engineeringadvies en managementgoedkeuring bij risico.

**Relatie met Value Stream**: vormt Offer en legt de eerste economische baseline vast.

### 4. Orderacceptatie

**Doel**: controleren of de klantopdracht overeenkomt met de offerte en uitvoerbaar is binnen gemaakte afspraken.

**Business value**: voorkomt stille scopewijziging en onrendabele of onuitvoerbare opdrachten.

**Eigenaar**: Sales of Orderadministratie, met besluitvorming door Directeur bij uitzonderingen.

**Input**: klantorder, offerte, contractvoorwaarden, leverdatum, prijsafspraken en eventuele wijzigingen.

**Output**: geaccepteerde order, orderbevestiging, commerciële baseline en vrijgave naar uitvoering.

**Afhankelijkheden**: kredietcontrole, capaciteit, materiaalrisico en technische haalbaarheid.

**Relatie met Value Stream**: markeert Order en activeert Engineer of Prepare.

### 5. Engineering

**Doel**: klantvraag vertalen naar een maakbare en toetsbare technische definitie.

**Business value**: verlaagt faalkosten door eenduidige tekeningen, specificaties, revisies en stuklijsten.

**Eigenaar**: Engineer.

**Input**: order, klanttekeningen, normen, technische eisen, calculatieaannames en lessons learned.

**Output**: tekeningen, modellen, stuklijsten, specificaties, vrijgavestatus en technische risico's.

**Afhankelijkheden**: klantgoedkeuring, normen, configuratieregels, leveranciersdata en interne maakbaarheid.

**Relatie met Value Stream**: vult Engineer en levert gecontroleerde informatie aan Prepare.

### 6. Werkvoorbereiding

**Doel**: technische definitie omzetten in uitvoerbare productie-instructies.

**Business value**: zorgt dat productie niet hoeft te interpreteren maar kan uitvoeren.

**Eigenaar**: Werkvoorbereider.

**Input**: vrijgegeven engineering, stuklijst, routing, normtijden, machine-eisen, kwaliteitsplan en levertijd.

**Output**: productieorder, bewerkingsvolgorde, materiaalbehoefte, gereedschap, werkinstructies en uitbestedingen.

**Afhankelijkheden**: engineeringvrijgave, capaciteit, materiaalbeschikbaarheid en kwaliteitsvereisten.

**Relatie met Value Stream**: vormt Prepare en maakt Plan, Source en Make mogelijk.

### 7. Planning en capaciteitssturing

**Doel**: werk in de juiste volgorde door mensen, machines en tijd laten stromen.

**Business value**: verhoogt leverbetrouwbaarheid en voorkomt dat lokale prioriteiten de totale keten verstoren.

**Eigenaar**: Planner.

**Input**: productieorders, leverdata, capaciteit, bezetting, materiaalstatus, verstoringen en prioriteiten.

**Output**: planning, vrijgavelijst, capaciteitsconflicten, escalaties en herplanningsbesluiten.

**Afhankelijkheden**: werkvoorbereiding, inkoop, magazijn, productievoortgang en commerciële prioriteit.

**Relatie met Value Stream**: bestuurt Plan en bewaakt de samenhang tussen Prepare, Source en Make.

### 8. Inkoop en leverancierssturing

**Doel**: externe materialen en diensten tijdig, juist en tegen passende voorwaarden beschikbaar maken.

**Business value**: beschermt marge en leverbetrouwbaarheid tegen materiaal- en leveranciersrisico.

**Eigenaar**: Inkoper.

**Input**: materiaalbehoefte, specificaties, voorkeurleveranciers, voorraadpositie, prijsafspraken en gewenste ontvangstdatum.

**Output**: inkooporders, bevestigde leverdata, prijsafspraken, leveranciersafwijkingen en ontvangstverwachting.

**Afhankelijkheden**: stuklijst, planning, cashflow, kwaliteitsvereisten en leverancierscapaciteit.

**Relatie met Value Stream**: realiseert Source en voedt Check wanneer leverancierskwaliteit relevant is.

### 9. Magazijn en voorraadbeheer

**Doel**: materialen fysiek en administratief betrouwbaar beschikbaar houden.

**Business value**: voorkomt stilstand door zoekgeraakte, foutieve of niet-vrijgegeven materialen.

**Eigenaar**: Magazijnmedewerker of Logistiek verantwoordelijke.

**Input**: ontvangsten, pakbonnen, inkooporders, reserveringen, picklijsten en retouren.

**Output**: vrijgegeven voorraad, locatiegegevens, materiaaluitgifte, voorraadcorrecties en ontvangstmeldingen.

**Afhankelijkheden**: inkoop, kwaliteit, planning en productie.

**Relatie met Value Stream**: ondersteunt Source, Make en Deliver.

### 10. Productie-uitvoering

**Doel**: geplande bewerkingen uitvoeren volgens instructie, kwaliteitseis en beschikbare capaciteit.

**Business value**: hier ontstaat de fysieke klantwaarde en wordt de commerciële belofte werkelijkheid.

**Eigenaar**: Productieleider; uitvoering door Operators.

**Input**: productieorder, werkinstructies, materiaal, gereedschap, planning en kwaliteitscriteria.

**Output**: voortgang, gereedmeldingen, verbruik, uren, afwijkingen, tussenproducten en eindproducten.

**Afhankelijkheden**: planning, magazijn, werkvoorbereiding, onderhoud en kwaliteit.

**Relatie met Value Stream**: vormt Make en levert feiten aan Check, Deliver en Invoice.

### 11. Kwaliteit en vrijgave

**Doel**: aantonen dat product en proces voldoen aan eisen voordat levering of volgende bewerking plaatsvindt.

**Business value**: voorkomt herstelkosten, claims en reputatieschade.

**Eigenaar**: Kwaliteitsmedewerker.

**Input**: specificaties, meetplan, normen, productiegegevens, leverancierscertificaten en afwijkingsmeldingen.

**Output**: keuringsresultaten, vrijgave, blokkade, afwijkingsrapport, herstelactie of klantdocumentatie.

**Afhankelijkheden**: engineering, productie, leverancier, klantafspraken en traceerbaarheid.

**Relatie met Value Stream**: vormt Check en bepaalt of Deliver mogelijk is.

### 12. Levering en logistiek

**Doel**: producten compleet, correct gedocumenteerd en op het afgesproken moment bij de klant krijgen.

**Business value**: maakt leverbetrouwbaarheid zichtbaar voor de klant en sluit operationele uitvoering af.

**Eigenaar**: Logistiek.

**Input**: vrijgegeven producten, afleveradres, verpakkingsinstructies, transportafspraken, exportdocumenten en leverdatum.

**Output**: verzending, pakbon, transportstatus, bewijs van levering en leveringsafwijkingen.

**Afhankelijkheden**: kwaliteit, magazijn, productie, klantcommunicatie en transporteur.

**Relatie met Value Stream**: realiseert Deliver.

### 13. Facturatie en financiële afhandeling

**Doel**: geleverde waarde omzetten in juiste, tijdige en controleerbare omzet.

**Business value**: beschermt cashflow, marge-inzicht en financiële betrouwbaarheid.

**Eigenaar**: Financiële administratie.

**Input**: order, levering, contractafspraken, meerwerk, uren, materiaalverbruik en factuurmomenten.

**Output**: factuur, omzetboeking, debiteurenpositie, margeanalyse en financiële signalen.

**Afhankelijkheden**: orderacceptatie, levering, productiegegevens en klantafspraken.

**Relatie met Value Stream**: vormt Invoice en levert feedback naar Offer en Order.

### 14. Service, nazorg en leren

**Doel**: klantwaarde na levering behouden en terugkoppeling gebruiken om het bedrijf te verbeteren.

**Business value**: verhoogt klantbinding, verlaagt herhaalfouten en creëert input voor verbeteringen.

**Eigenaar**: Servicemonteur of Servicecoördinator.

**Input**: klantmelding, garantieafspraak, installatiegegevens, serienummer, onderhoudshistorie en eerdere afwijkingen.

**Output**: serviceverslag, oplossing, onderdelenverbruik, vervolgactie, claimanalyse en lessons learned.

**Afhankelijkheden**: engineering, kwaliteit, magazijn, planning en financiële administratie.

**Relatie met Value Stream**: vormt Service en sluit de feedbackloop naar Lead, Offer, Engineer en Make.

## Processen als één geheel

Geen enkel proces is zelfstandig succesvol. Een scherpe offerte zonder maakbare engineering leidt tot verstoringen. Een perfecte planning zonder materiaalbeschikbaarheid is schijnzekerheid. Een snelle productie zonder kwaliteitsvrijgave creëert risico voor klant en bedrijf. Dimstar moet daarom niet optimaliseren voor afzonderlijke afdelingen, maar voor ketenbetrouwbaarheid: elke stap levert informatie op die de volgende stap nodig heeft, en elke afwijking moet terugstromen naar de plek waar toekomstige beslissingen beter kunnen worden genomen.
