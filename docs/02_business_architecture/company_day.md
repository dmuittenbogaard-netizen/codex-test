---
title: Een dag in een maakbedrijf
status: draft
owner: Dimstar
last_updated: 2026-06-30
version: 0.3
---

# Een dag in een maakbedrijf

## Design Authority Reference

**Gerelateerde documenten**

- `/docs/02_business_architecture/business_processes.md`
- `/docs/02_business_architecture/roles.md`
- `/docs/02_business_architecture/personas.md`
- `/docs/01_foundation/value_stream.md`

**Gerelateerde modules**

Relatiebeheer, offerte, calculatie, orderbeheer, engineering, werkvoorbereiding, planning, inkoop, magazijn, productie, kwaliteit, logistiek, finance en service.

**Gerelateerde rollen**

Sales, Accountmanager, Calculator, Engineer, Werkvoorbereider, Planner, Inkoper, Magazijnmedewerker, Productieleider, Operator, Kwaliteitsmedewerker, Logistiek, Financiële administratie, Servicemonteur en Directeur.

**Gerelateerde Value Stream stappen**

Lead, Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service.

**Gerelateerde ADR's**

- ADR's over ketensturing, overdracht, brondata en beslisregistratie in `/docs/00_governance/decision_log.md`.

**Status**

Draft. Dit scenario is een referentie voor UX, procesontwerp en workflowvalidatie.

## Doel van dit verhaal

Een opdracht beweegt nooit als een administratief dossier door een bedrijf. Zij beweegt als een reeks beslissingen, verwachtingen en fysieke afhankelijkheden. Dit verhaal volgt één opdracht gedurende meerdere weken om zichtbaar te maken waarom informatie op het juiste moment beschikbaar moet zijn, wie daarop vertrouwt en hoe kleine onduidelijkheden later grote verstoringen kunnen worden.

## Week 1, maandag 08:00 - de telefoon

Om 08:00 belt een bestaande klant. Een productielijn moet worden uitgebreid met een klantspecifieke doseermodule. De klant wil binnen zes weken leveren omdat een eigen onderhoudsstop al gepland staat.

Sales neemt het gesprek aan. Het doel is niet direct verkopen, maar begrijpen of de vraag past bij het bedrijf. De klant noemt capaciteit, aansluitmaten, hygiëne-eisen en een gewenste leverdatum. Sales legt vast wie beslist, waarom de datum belangrijk is en welke documenten nog volgen.

De informatie is nodig omdat een ogenschijnlijk eenvoudige module engineering, speciale materialen, kwaliteitsdocumentatie en montage op locatie kan vragen. Als deze context ontbreekt, rekent de calculator later op een te smalle scope.

## Maandag 10:30 - van lead naar intake

De Accountmanager bekijkt de klantgeschiedenis. Eerdere opdrachten waren technisch succesvol, maar er was discussie over meerwerk. Daarom wordt bij intake expliciet gevraagd welke wijzigingen binnen scope vallen en wie klantgoedkeuring mag geven.

De Calculator en Engineer sluiten kort aan. Zij beoordelen of de vraag lijkt op eerdere modules. De eerste beslissing is kwalificatie: is dit een kans die past bij strategie, capaciteit en risico? De Directeur hoeft nog niet te beslissen, maar wil geïnformeerd worden omdat de levertijd krap is.

De lead wordt een gekwalificeerde aanvraag. De output is geen offerte, maar een gedeeld beeld: wat weten we, wat weten we niet en wie moet iets uitzoeken.

## Woensdag 09:00 - calculatie

De klant levert schetsen, een gewenste capaciteit en een lijst met normen. De Calculator bouwt de kostprijs op. Materiaal, engineeringuren, assemblage, keuring, documentatie, transport en service-inbedrijfstelling worden apart ingeschat.

De Engineer markeert twee technische risico's: de aansluitmaat wijkt af van de standaardmodule en de klant vraagt een reinigbare uitvoering. De Inkoper vraagt een richtprijs voor RVS-componenten op. De Planner geeft een indicatie dat assemblagecapaciteit in week 5 krap is.

Deze informatie beweegt door de organisatie omdat prijs en leverdatum niet alleen commerciële keuzes zijn. Zij zijn afhankelijk van technische maakbaarheid, materiaalbeschikbaarheid en capaciteit.

## Vrijdag 14:00 - offertebesluit

De offerte is klaar. De Directeur beoordeelt de marge en het risico. Er wordt besloten een geldigheidstermijn op materiaalprijzen op te nemen en klantgoedkeuring op het detailontwerp als mijlpaal te benoemen.

De Accountmanager bespreekt de offerte met de klant. De belofte is bewust concreet: scope, aannames, levertijd, documentatie en uitsluitingen staan vast. Daarmee ontstaat een commerciële baseline. Later in de keten kan men terugzien wat is afgesproken en waarom.

## Week 2, dinsdag 11:00 - opdracht ontvangen

De klant stuurt een inkooporder. De Accountmanager vergelijkt deze met de offerte. De leverdatum klopt, maar de klant heeft extra documentatie toegevoegd. Dat is een wijziging. De beslissing is of dit binnen de prijs valt of als meerwerk wordt bevestigd.

Na afstemming accepteert het bedrijf de order met een aanvullende regel voor documentatie. De orderbevestiging gaat naar de klant. Intern ontstaat nu verplichting: engineering mag starten, werkvoorbereiding kan capaciteit reserveren en inkoop mag lange levertijdcomponenten voorbereiden.

## Woensdag 13:00 - engineering start

De Engineer vertaalt de klantvraag naar een technisch ontwerp. Zij gebruikt de offerteaannames, eerdere modules en de normenlijst. De klant moet een aansluitdetail bevestigen voordat de definitieve stuklijst vrijgegeven kan worden.

Engineering produceert niet alleen tekeningen. Het produceert beslissingen: welke oplossing is maakbaar, welke revisie is geldig, welke componenten zijn kritisch en welke eisen moeten worden gekeurd. Deze beslissingen worden later door werkvoorbereiding, inkoop, productie en kwaliteit gebruikt.

## Week 3, maandag 15:00 - technische vrijgave

De klant keurt het aansluitdetail goed. De Engineer geeft revisie A vrij. De stuklijst bevat standaardcomponenten, RVS-maakdelen en een ingekochte sensor met levertijdrisico.

De vrijgave is een belangrijk moment. Vanaf nu mag de Werkvoorbereider de productieorder definitief maken. De Inkoper mag bestellen. De Planner kan capaciteit met meer zekerheid reserveren. Als engineering later wijzigt, moet duidelijk zijn wie geraakt wordt.

## Dinsdag 09:30 - werkvoorbereiding

De Werkvoorbereider zet de technische definitie om naar een uitvoerbare route: zagen, lassen, nabewerken, assemblage, lekcontrole, eindkeuring en verpakking. Hij voegt werkinstructies toe voor reinigbaar lassen en markeert de sensor als kritiek materiaal.

De vraag is steeds: kan een operator dit uitvoeren zonder interpretatie? Waar instructies ontbreken, ontstaat later wachttijd of kwaliteitsrisico. De Werkvoorbereider legt daarom ook vast welke meetpunten door Kwaliteit moeten worden gecontroleerd.

## Woensdag 08:00 - planning

De Planner ziet dat lassen in week 4 past, maar assemblage in week 5 botst met twee andere spoedorders. Zij bespreekt dit met de Productieleider. Er wordt besloten om voorbereidende assemblage eerder te starten zodra materiaal beschikbaar is.

De planning is geen kalender alleen. Het is een afspraak tussen verkoopbelofte, materiaalwerkelijkheid en productiecapaciteit. De Planner legt een risico vast: als de sensor later dan vrijdag week 4 binnenkomt, schuift de eindtest.

## Donderdag 10:00 - inkoop

De Inkoper plaatst orders voor RVS-materiaal, pakkingen en de sensor. De leverancier bevestigt de sensor pas voor week 5 woensdag. Dat is te laat voor de oorspronkelijke testplanning.

Nu beweegt informatie terug. De Inkoper meldt het risico aan Planner en Werkvoorbereider. De Engineer beoordeelt een alternatief type. De Accountmanager hoeft de klant nog niet te bellen, omdat er een haalbaar alternatief lijkt. De beslissing is technisch en logistiek, niet alleen commercieel.

## Week 4, maandag 07:45 - dagstart productie

De Productieleider bespreekt de dagplanning. De maakdelen zijn vrijgegeven en materiaal ligt klaar. Operators controleren de actuele tekening en instructie. Een operator ziet dat een lasdetail lastig bereikbaar is en meldt dit direct.

De Werkvoorbereider komt naar de werkvloer. Samen besluiten zij een hulpstuk te gebruiken. Deze terugkoppeling wordt vastgelegd, omdat dezelfde module waarschijnlijk vaker wordt verkocht. Het bedrijf leert tijdens uitvoering.

## Woensdag 16:00 - kwaliteitscontrole onderweg

Kwaliteit voert een tussencontrole uit op lasnaden en maatvoering. Eén maat zit binnen tolerantie, maar dicht tegen de grens. De Kwaliteitsmedewerker geeft vrij met opmerking en vraagt productie extra aandacht bij assemblage.

Dit moment voorkomt dat een twijfel pas bij eindkeuring zichtbaar wordt. Kwaliteit is geen eindstation, maar een proces dat informatie teruggeeft terwijl bijsturen nog goedkoop is.

## Week 5, dinsdag 09:00 - materiaalafwijking

De alternatieve sensor is binnen. Magazijn ontvangt de levering en ziet dat het certificaat ontbreekt. De sensor wordt administratief ontvangen, maar kwaliteitsmatig geblokkeerd.

De Inkoper vraagt het certificaat op. De Planner ziet dat assemblage morgen start en zet het risico op de escalatielijst. De Kwaliteitsmedewerker bepaalt dat montage fysiek mag starten, maar eindvrijgave niet mag plaatsvinden zonder certificaat. Zo blijft flow mogelijk zonder kwaliteit te negeren.

## Donderdag 14:30 - assemblage en test

Operators assembleren de module. Zij registreren uren, verbruik en afwijkingen. Tijdens test blijkt een pakking niet goed te sluiten. Productie stopt niet blind; de Productieleider, Engineer en Kwaliteit beoordelen de oorzaak.

De beslissing is of het een montagefout, ontwerprisico of leveranciersprobleem is. De oorzaak blijkt montagegevoeligheid. Werkvoorbereiding past de instructie aan en Kwaliteit voegt een extra controlepunt toe. De order loopt door, maar de organisatie heeft geleerd.

## Week 6, maandag 11:00 - eindkeuring

Het ontbrekende certificaat is binnen. Kwaliteit voert eindkeuring uit, controleert documentatie en geeft de module vrij. Logistiek ontvangt de verzendopdracht en controleert verpakking, afleveradres en transportdatum.

Vrijgave betekent meer dan klaar zijn. Het betekent dat het bedrijf kan aantonen dat de klant krijgt wat is afgesproken. Die aantoonbaarheid is essentieel voor vertrouwen, facturatie en eventuele service later.

## Dinsdag 07:30 - levering

Logistiek verpakt de module en geeft deze mee aan de transporteur. De pakbon en verzendmelding gaan naar de klant. De Accountmanager informeert de klant proactief over aankomst en geplande inbedrijfstelling.

De informatie stroomt nu naar Finance. Omdat levering heeft plaatsgevonden en de ordervoorwaarden facturatie bij levering toestaan, mag de factuur worden voorbereid.

## Woensdag 10:00 - factuur

Financiële administratie controleert order, levering, meerwerkdocumentatie en betalingscondities. De extra documentatie uit de orderacceptatie is opgenomen, dus er is geen discussie over facturabele scope.

De factuur wordt verstuurd. Finance registreert ook de marge-indicatie. De Directeur ziet dat de marge lager is dan begroot door extra montage-uren. Dat is geen boekhoudkundig detail, maar input voor toekomstige calculaties en ontwerpverbetering.

## Week 7, vrijdag 08:30 - service en nazorg

De Servicemonteur gaat naar de klant voor inbedrijfstelling. Hij ziet dat de module goed functioneert, maar dat de klantinstallatie minder ruimte biedt dan verwacht. Hij maakt foto's, registreert instellingen en noteert een aanbeveling voor toekomstige offertes: altijd een ruimtecheck opnemen bij dit type module.

Service sluit de opdracht niet alleen af. Service brengt werkelijkheid terug naar Sales, Engineering, Calculatie en Werkvoorbereiding. Daardoor wordt een volgende opdracht beter ingeschat, beter ontworpen en rustiger uitgevoerd.

## Wat dit verhaal laat zien

Deze ene opdracht raakt alle stappen van de Value Stream. Elke rol heeft een eigen doel, maar geen enkele rol bezit de volledige waarheid. Betrouwbaarheid ontstaat wanneer informatie expliciet door de keten beweegt: van klantvraag naar offerte, van offerte naar order, van order naar engineering, van engineering naar productie, van productie naar kwaliteit, van levering naar factuur en van service terug naar verbetering.

Dimstar moet dit verhaal kunnen dragen. Niet door afdelingen te digitaliseren als losse eilanden, maar door beslissingen, afhankelijkheden en overdrachten zichtbaar te maken op het moment dat zij ertoe doen.
