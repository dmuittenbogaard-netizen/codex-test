---
title: Personas
status: draft
owner: Dimstar
last_updated: 2026-06-30
version: 0.3
---

# Personas

## Design Authority Reference

**Gerelateerde documenten**

- `/docs/02_business_architecture/business_processes.md`
- `/docs/02_business_architecture/roles.md`
- `/docs/02_business_architecture/company_day.md`
- `/docs/01_foundation/value_stream.md`

**Gerelateerde modules**

Planning, werkvoorbereiding, engineering, managementoverzicht, productie, inkoop, kwaliteit en orderbeheer.

**Gerelateerde rollen**

Planner, Werkvoorbereider, Engineer, Directeur, Productieleider en Inkoper.

**Gerelateerde Value Stream stappen**

Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver en Invoice.

**Gerelateerde ADR's**

- ADR's over gebruikerscontext, informatieprioriteit en AI-ondersteuning in `/docs/00_governance/decision_log.md`.

**Status**

Draft. Personas zijn gebaseerd op realistische gebruikers in project- en ordergestuurde maakbedrijven.

## Doel van dit document

Personas bestaan om ontwerpbeslissingen te toetsen aan dagelijkse praktijk. Ze zijn geen marketingprofielen en geen abstracte doelgroepen. Ze beschrijven mensen die onder tijdsdruk beslissingen nemen met onvolledige informatie. Dimstar moet hun werk rustiger, betrouwbaarder en beter overdraagbaar maken.

## Persona 1: Marieke de Vries

**Functie**: Planner bij een middelgrote machinebouwer.

**Ervaring**: 14 jaar planning en productiecoördinatie, begonnen op de werkvloer.

**Digitale vaardigheden**: praktisch sterk; gebruikt spreadsheets, planborden en ERP, maar vermijdt complexe instellingen.

**Belangrijkste frustraties**: materiaalstatus is niet betrouwbaar, engineeringwijzigingen komen te laat, spoedorders verstoren de weekplanning en voortgang wordt pas gemeld als het misgaat.

**Belangrijkste doelen**: leverdata halen, rust creëren in productie, knelpunten vroeg zichtbaar maken en prioriteiten onderbouwd bespreken.

**Waar wordt tijd verloren**: bellen met magazijn en inkoop, zoeken naar actuele revisies, handmatig schuiven in Excel en controleren of werk echt startklaar is.

**Cruciale informatie**: leverdatum, routing, normtijd, capaciteit, materiaalbeschikbaarheid, kwaliteitsblokkades, orderprioriteit en voortgang per bewerking.

**Dagelijkse schermen**: capaciteitsplanning, orderlijst, materiaalstatus, voortgangsbord, knelpuntenoverzicht en escalatielijst.

**Hoe AI kan helpen**: risico's in de planning signaleren, verklaren waarom een order niet startklaar is, alternatieve planningsscenario's voorstellen en wijzigingen samenvatten sinds de vorige dagstart.

## Persona 2: Erik Jansen

**Functie**: Werkvoorbereider bij een toeleverancier voor plaatwerk en assemblage.

**Ervaring**: 9 jaar werkvoorbereiding, daarvoor CNC-operator.

**Digitale vaardigheden**: goed met CAD-viewers, ERP en productiedata; kritisch op dubbele invoer.

**Belangrijkste frustraties**: onduidelijke klanttekeningen, ontbrekende stuklijstregels, vragen uit productie over zaken die al eerder zijn opgelost en te weinig tijd om instructies goed vast te leggen.

**Belangrijkste doelen**: productieorders volledig vrijgeven, maakbaarheid verbeteren, herwerk voorkomen en standaardroutes hergebruiken.

**Waar wordt tijd verloren**: zoeken naar oude vergelijkbare orders, controleren van materiaalcodes, corrigeren van routings en beantwoorden van ad-hocvragen.

**Cruciale informatie**: vrijgegeven revisie, stuklijst, bewerkingsroute, machinegeschiktheid, materiaalbeschikbaarheid, uitbesteding en kwaliteitscriteria.

**Dagelijkse schermen**: ordervoorbereiding, stuklijst, routing, werkinstructies, materiaalbehoefte en vragen uit productie.

**Hoe AI kan helpen**: vergelijkbare orders vinden, ontbrekende informatie signaleren, conceptinstructies voorstellen en afwijkingen tussen offerte, engineering en werkvoorbereiding uitleggen.

## Persona 3: Aisha Bakker

**Functie**: Engineer bij een projectgestuurde apparatenbouwer.

**Ervaring**: 7 jaar mechanical engineering, ervaring met klant-specifieke modules.

**Digitale vaardigheden**: hoog; werkt dagelijks met CAD, PDM en technische documentatie.

**Belangrijkste frustraties**: commerciële afspraken zijn niet technisch expliciet, klantwijzigingen worden informeel doorgegeven en productiefeedback bereikt engineering te laat.

**Belangrijkste doelen**: maakbare ontwerpen opleveren, revisies beheersen, technische risico's vroeg benoemen en hergebruik vergroten.

**Waar wordt tijd verloren**: achterhalen van klantcontext, controleren welke afspraak leidend is, verwerken van late wijzigingen en beantwoorden van dezelfde maakbaarheidsvragen.

**Cruciale informatie**: klantvereisten, offerteaannames, normen, revisiestatus, lessons learned, maakbaarheidsfeedback en servicehistorie.

**Dagelijkse schermen**: engineeringtaken, ordercontext, stuklijststatus, revisieoverzicht, technische afwijkingen en vrijgaveworkflow.

**Hoe AI kan helpen**: klantvraag samenvatten, risico's uit eerdere projecten tonen, revisieverschillen uitleggen en conceptantwoorden maken voor technische klantvragen.

## Persona 4: René van Dijk

**Functie**: Directeur-eigenaar van een groeiend maakbedrijf.

**Ervaring**: 25 jaar in techniek en ondernemerschap.

**Digitale vaardigheden**: gemiddeld; gebruikt dashboards als deze betrouwbaar zijn en snel antwoord geven.

**Belangrijkste frustraties**: omzet lijkt goed maar marge valt tegen, problemen worden te laat geëscaleerd, rapportages spreken elkaar tegen en beslissingen hangen te veel aan informele kennis.

**Belangrijkste doelen**: voorspelbare groei, grip op marge, betere leverbetrouwbaarheid, minder afhankelijkheid van sleutelfiguren en onderbouwde investeringen.

**Waar wordt tijd verloren**: managementinformatie controleren, uitzonderingen najagen, discussies over feiten beslechten en brandjes blussen bij klanten.

**Cruciale informatie**: orderintake, marge, bezetting, leverbetrouwbaarheid, cashflow, kwaliteitskosten, materiaalrisico's en escalaties.

**Dagelijkse schermen**: managementdashboard, orderportefeuille, margeoverzicht, capaciteitsrisico's, cashflow-indicatoren en escalaties.

**Hoe AI kan helpen**: afwijkingen duiden, oorzaken achter KPI's samenvatten, scenario's voor capaciteit of marge voorbereiden en besluitenlijsten uit overleggen structureren.

## Persona 5: Fatima El Amrani

**Functie**: Productieleider bij een assemblagebedrijf.

**Ervaring**: 18 jaar productie, waarvan 6 jaar leidinggevend.

**Digitale vaardigheden**: praktisch; wil informatie op grote schermen en tablets, niet in administratieve formulieren.

**Belangrijkste frustraties**: werk wordt vrijgegeven terwijl materiaal ontbreekt, operators registreren te laat, tekeningen zijn soms verouderd en verstoringen worden gezien als productieprobleem terwijl de oorzaak eerder in de keten ligt.

**Belangrijkste doelen**: dagplanning halen, mensen goed inzetten, veiligheid en kwaliteit borgen en verstoringen snel oplossen.

**Waar wordt tijd verloren**: zoeken naar prioriteit, wachten op materiaal, vragen aan werkvoorbereiding en corrigeren van onvolledige registraties.

**Cruciale informatie**: dagplanning, bezetting, werkorderstatus, materiaalvrijgave, actuele instructies, kwaliteitsblokkades en afwijkingen.

**Dagelijkse schermen**: productiebord, teamplanning, werkorderdetail, afwijkingsmelding, voortgangsregistratie en dagstartoverzicht.

**Hoe AI kan helpen**: dagstart samenvatten, verstoringen clusteren op oorzaak, operators naar juiste instructies leiden en ontbrekende registraties signaleren.

## Persona 6: Tom Smit

**Functie**: Inkoper bij een high-mix low-volume machinebouwer.

**Ervaring**: 11 jaar operationele en tactische inkoop.

**Digitale vaardigheden**: goed; werkt snel met leveranciersportalen, spreadsheets en ERP.

**Belangrijkste frustraties**: specificaties wijzigen na bestelling, urgentie is niet altijd duidelijk, leveranciersbevestigingen ontbreken en alternatieven worden laat beoordeeld.

**Belangrijkste doelen**: materialen op tijd binnen, prijsrisico beperken, leveranciers betrouwbaar houden en planning vroeg waarschuwen.

**Waar wordt tijd verloren**: nabellen van bevestigingen, uitzoeken welke order echt kritiek is, vergelijken van alternatieven en herstellen van foutieve specificaties.

**Cruciale informatie**: materiaalbehoefte, gewenste ontvangstdatum, orderprioriteit, specificatie en revisie, voorraad, leveranciersprestatie en impact bij te late levering.

**Dagelijkse schermen**: inkoopbehoeften, leveranciersorders, bevestigingsbewaking, materiaalrisico's, voorraad en orderimpact.

**Hoe AI kan helpen**: leverrisico's prioriteren, leveranciersmails samenvatten, alternatieven voorstellen op basis van eerdere aankopen en impact op planning uitleggen.
