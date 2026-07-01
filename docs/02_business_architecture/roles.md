---
title: Roles
status: draft
owner: Dimstar
last_updated: 2026-06-30
version: 0.3
---

# Roles

## Design Authority Reference

**Gerelateerde documenten**

- `/docs/02_business_architecture/business_processes.md`
- `/docs/02_business_architecture/personas.md`
- `/docs/02_business_architecture/company_day.md`
- `/docs/01_foundation/value_stream.md`

**Gerelateerde modules**

Relatiebeheer, offerte, calculatie, engineering, werkvoorbereiding, planning, inkoop, magazijn, productie, kwaliteit, logistiek, service en finance.

**Gerelateerde rollen**

Alle rollen in dit document.

**Gerelateerde Value Stream stappen**

Lead, Offer, Order, Engineer, Prepare, Plan, Source, Make, Check, Deliver, Invoice en Service.

**Gerelateerde ADR's**

- ADR's over rolverantwoordelijkheid, procesoverdracht en informatie-eigenaarschap in `/docs/00_governance/decision_log.md`.

**Status**

Draft. Dit document beschrijft dagelijkse bedrijfsrollen, niet een autorisatie- of rechtenmodel.

## Doel van dit document

Rollen bestaan omdat werk in een maakbedrijf verschillende vormen van aandacht vraagt. De ene rol beschermt klantrelaties, de andere technische juistheid, materiaalbeschikbaarheid, flow, kwaliteit of financiële controle. Dimstar ondersteunt deze rollen door hun dagelijkse beslissingen te voeden met betrouwbare informatie en door overdrachten expliciet te maken.

## Directeur

**Doel**: richting geven, prioriteiten stellen en bewaken dat commerciële groei, leverbetrouwbaarheid en rendement in balans blijven.

**Verantwoordelijkheden**: strategie, klant- en marktkeuzes, investeringen, escalaties, margebeleid, personele capaciteit en risicobesluiten.

**Dagelijkse werkzaamheden**: orderportefeuille beoordelen, knelpunten bespreken, grote offertes of afwijkingen accorderen, klantcontact onderhouden en managementinformatie interpreteren.

**Beslissingen**: welke orders worden aangenomen, welke klant krijgt prioriteit, wanneer wordt geïnvesteerd, welke risico's zijn acceptabel en waar moet worden geëscaleerd.

**Benodigde informatie**: pijplijn, orderboek, marge, cashflow, bezetting, leverbetrouwbaarheid, kwaliteitskosten en klanttevredenheid.

**Geproduceerde informatie**: prioriteiten, besluiten, kaders, goedkeuringen en strategische keuzes.

**Belangrijkste KPI's**: omzet, brutomarge, leverbetrouwbaarheid, orderintake, onderhanden werk, cashflow en faalkosten.

**Samenwerking**: met Sales, Productieleider, Planner, Finance, Engineering en Inkoop.

**Ondersteuning door Dimstar**: managementoverzicht over ketenstatus, risico's, marges, capaciteit en escalaties zonder details uit losse systemen te hoeven reconstrueren.

## Sales

**Doel**: marktvraag ontwikkelen tot kansrijke klantvragen.

**Verantwoordelijkheden**: leadopvolging, klantcommunicatie, positionering, commerciële afspraken en overdracht naar calculatie.

**Dagelijkse werkzaamheden**: bellen, klantbezoeken, aanvragen beoordelen, verwachtingen managen, offertes opvolgen en commerciële signalen vastleggen.

**Beslissingen**: welke aanvraag verdient opvolging, welke klantverwachting moet worden bijgesteld en wanneer is technische ondersteuning nodig.

**Benodigde informatie**: klantgeschiedenis, lopende offertes, productmogelijkheden, levertijdindicaties en commerciële voorwaarden.

**Geproduceerde informatie**: leads, klantnotities, aanvraagcontext, verkoopkans en vervolgstappen.

**Belangrijkste KPI's**: conversie, offertewaarde, responstijd, klantretentie en orderintake.

**Samenwerking**: met Accountmanager, Calculator, Directeur en Service.

**Ondersteuning door Dimstar**: centrale klant- en leadinformatie, offertevoortgang, opvolgtaken en inzicht in eerdere orders en issues.

## Accountmanager

**Doel**: klantrelatie en commerciële belofte gedurende de keten bewaken.

**Verantwoordelijkheden**: klantafspraken, verwachtingen, escalaties, contractvoorwaarden en commerciële continuïteit.

**Dagelijkse werkzaamheden**: klantvragen verduidelijken, offertes bespreken, wijzigingen afstemmen, leverstatus communiceren en klachten begeleiden.

**Beslissingen**: wanneer een wijziging meerwerk is, wanneer de klant geïnformeerd moet worden en welke afspraak commercieel bindend is.

**Benodigde informatie**: orderstatus, planning, afwijkingen, offertes, contracten en klantprioriteiten.

**Geproduceerde informatie**: klantbesluiten, wijzigingsverzoeken, afspraken en escalaties.

**Belangrijkste KPI's**: klanttevredenheid, herhaalorders, margebehoud, tijdige opvolging en klachtenafhandeling.

**Samenwerking**: met Sales, Calculator, Planner, Productieleider, Kwaliteit en Finance.

**Ondersteuning door Dimstar**: één beeld van klant, offerte, order, voortgang en openstaande beslissingen.

## Calculator

**Doel**: klantvraag vertalen naar prijs, levertijd en risico op basis van realistische kosten.

**Verantwoordelijkheden**: kostprijsopbouw, aannames, normtijden, materiaalprijzen, margevoorstel en offertebasis.

**Dagelijkse werkzaamheden**: tekeningen lezen, bewerkingen inschatten, leveranciersprijzen opvragen, alternatieven vergelijken en calculaties documenteren.

**Beslissingen**: welke aannames zijn verantwoord, welke risico-opslag is nodig, welke levertijd is realistisch en wanneer is engineering nodig.

**Benodigde informatie**: specificaties, historische nacalculatie, tarieven, voorraadprijzen, leveranciersoffertes en capaciteitsindicaties.

**Geproduceerde informatie**: calculatie, kostprijs, offerte-input, risico's en nacalculatiepunten.

**Belangrijkste KPI's**: calculatienauwkeurigheid, doorlooptijd offerte, hitratio met marge en afwijking voor- versus nacalculatie.

**Samenwerking**: met Sales, Engineer, Inkoper, Planner en Directeur.

**Ondersteuning door Dimstar**: hergebruik van eerdere calculaties, traceerbare aannames en koppeling tussen offertebasis en orderuitvoering.

## Engineer

**Doel**: een klantvraag technisch correct, maakbaar en controleerbaar maken.

**Verantwoordelijkheden**: ontwerp, revisiebeheer, stuklijsten, specificaties, normen, technische vrijgave en maakbaarheidsanalyse.

**Dagelijkse werkzaamheden**: ontwerpen, tekenen, berekenen, klantvragen beantwoorden, stuklijsten opstellen en technische wijzigingen verwerken.

**Beslissingen**: welke oplossing voldoet, welke tolerantie nodig is, wat vrijgegeven kan worden en welke afwijking technisch acceptabel is.

**Benodigde informatie**: klantvereisten, offerteaannames, normen, eerdere ontwerpen, leveranciersdata en feedback uit productie.

**Geproduceerde informatie**: tekeningen, modellen, stuklijsten, revisies, specificaties en technische risico's.

**Belangrijkste KPI's**: first-time-right vrijgave, aantal revisies na vrijgave, engineeringdoorlooptijd en technische faalkosten.

**Samenwerking**: met Calculator, Werkvoorbereider, Kwaliteit, Productie en Service.

**Ondersteuning door Dimstar**: zicht op ordercontext, revisiestatus, vrijgavepunten, technische afwijkingen en feedback uit productie en service.

## Werkvoorbereider

**Doel**: engineering vertalen naar een productieorder die zonder interpretatie uitgevoerd kan worden.

**Verantwoordelijkheden**: routing, werkinstructies, materiaalreserveringen, gereedschappen, uitbesteding, normtijden en kwaliteitsinstructies.

**Dagelijkse werkzaamheden**: productieorders aanmaken, bewerkingsvolgorde bepalen, materiaalbehoefte controleren, instructies schrijven en vragen uit productie oplossen.

**Beslissingen**: welke bewerkingsroute passend is, wat intern of extern gebeurt, welke voorbereiding compleet genoeg is en wat naar planning kan.

**Benodigde informatie**: vrijgegeven tekeningen, stuklijsten, machinecapaciteiten, voorraad, leveranciersopties en kwaliteitscriteria.

**Geproduceerde informatie**: productieorder, routing, instructies, materiaalbehoefte en uitbestedingsopdrachten.

**Belangrijkste KPI's**: volledigheid bij vrijgave, aantal productiestops door ontbrekende info, voorbereidingsdoorlooptijd en routingnauwkeurigheid.

**Samenwerking**: met Engineer, Planner, Inkoper, Magazijn, Productieleider en Kwaliteit.

**Ondersteuning door Dimstar**: expliciete vrijgavestatus, materiaal- en instructiecontrole en overdracht naar planning en productie.

## Planner

**Doel**: de orderstroom beheersen zodat leverdata haalbaar blijven en capaciteit effectief wordt gebruikt.

**Verantwoordelijkheden**: capaciteitsplanning, prioriteiten, vrijgavevolgorde, herplanning, knelpunten en escalaties.

**Dagelijkse werkzaamheden**: planning actualiseren, materiaalstatus controleren, verstoringen verwerken, overleg met productie voeren en klantprioriteiten vertalen.

**Beslissingen**: welk werk start, wat schuift, waar overcapaciteit nodig is en wanneer management of klant moet worden geïnformeerd.

**Benodigde informatie**: orderboek, routings, normtijden, bezetting, materiaalbeschikbaarheid, leverdata en voortgang.

**Geproduceerde informatie**: planning, prioriteitenlijst, capaciteitsconflicten, vrijgavebesluiten en escalaties.

**Belangrijkste KPI's**: leverbetrouwbaarheid, planstabiliteit, doorlooptijd, bezettingsgraad en wachttijd door ontbrekend materiaal.

**Samenwerking**: met Werkvoorbereider, Inkoper, Magazijn, Productieleider, Sales en Directeur.

**Ondersteuning door Dimstar**: integraal beeld van orders, capaciteit, materiaal, voortgang en risico's.

## Inkoper

**Doel**: materialen en externe diensten beschikbaar maken op het moment dat de keten ze nodig heeft.

**Verantwoordelijkheden**: leveranciersselectie, prijsafspraken, inkooporders, leverbewaking, materiaalrisico's en leveranciersafwijkingen.

**Dagelijkse werkzaamheden**: aanvragen uitzetten, orders plaatsen, bevestigingen controleren, levertijden bewaken en alternatieven zoeken bij tekorten.

**Beslissingen**: welke leverancier wordt gekozen, wanneer moet versneld worden, wat is acceptabel alternatief en welke afwijking vraagt escalatie.

**Benodigde informatie**: materiaalbehoefte, specificaties, planning, voorraad, leveranciersprestaties en budget.

**Geproduceerde informatie**: inkooporder, bevestigde leverdatum, prijsinformatie, leveranciersnotities en risico's.

**Belangrijkste KPI's**: leverbetrouwbaarheid leveranciers, inkoopprijsafwijking, spoedinkopen, materiaalbeschikbaarheid en leverancierskwaliteit.

**Samenwerking**: met Werkvoorbereider, Planner, Magazijn, Kwaliteit en Finance.

**Ondersteuning door Dimstar**: zicht op vraag, prioriteit, bevestigde leveringen, afwijkingen en impact op planning.

## Magazijnmedewerker

**Doel**: materialen betrouwbaar ontvangen, bewaren, vinden, uitgeven en administratief verwerken.

**Verantwoordelijkheden**: ontvangst, locatiebeheer, picking, uitgifte, voorraadcorrectie, retouren en signalering van afwijkingen.

**Dagelijkse werkzaamheden**: goederen ontvangen, tellen, labels controleren, picklijsten lopen, materiaal klaarzetten en voorraadverschillen melden.

**Beslissingen**: wat kan worden vrijgegeven, wat moet worden geblokkeerd, waar wordt materiaal opgeslagen en wanneer is kwaliteitscontrole nodig.

**Benodigde informatie**: inkooporders, ontvangstverwachtingen, locaties, reserveringen, keuringsstatus en productieprioriteit.

**Geproduceerde informatie**: ontvangstmelding, voorraadmutatie, pickstatus, blokkade en afwijkingsmelding.

**Belangrijkste KPI's**: voorraadbetrouwbaarheid, picknauwkeurigheid, ontvangstdoorlooptijd en materiaaltekorten door magazijnfouten.

**Samenwerking**: met Inkoper, Planner, Productieleider, Operator, Kwaliteit en Logistiek.

**Ondersteuning door Dimstar**: actuele voorraadlocaties, reserveringen, ontvangstcontrole en directe terugmelding van afwijkingen.

## Productieleider

**Doel**: productiecapaciteit, mensen, kwaliteit en voortgang dagelijks aansturen.

**Verantwoordelijkheden**: werkverdeling, voortgang, verstoringen, veiligheid, productiviteit, discipline in registratie en teamontwikkeling.

**Dagelijkse werkzaamheden**: dagstart leiden, planning vertalen naar werkplekken, problemen oplossen, voortgang bewaken en escalaties bespreken.

**Beslissingen**: welke operator doet welk werk, welke verstoring krijgt prioriteit, wanneer wordt werk gestopt en wanneer is herplanning nodig.

**Benodigde informatie**: planning, orderinstructies, bezetting, machinebeschikbaarheid, materiaalstatus, kwaliteitsmeldingen en voortgang.

**Geproduceerde informatie**: voortgang, verstoringen, capaciteitsfeedback, verbeterpunten en escalaties.

**Belangrijkste KPI's**: output, productiviteit, leverbetrouwbaarheid, stilstand, herwerk en veiligheidsmeldingen.

**Samenwerking**: met Planner, Werkvoorbereider, Operators, Kwaliteit, Magazijn en Directeur.

**Ondersteuning door Dimstar**: dagplanning, werkstatus, afwijkingen, prioriteiten en teamoverzicht.

## Operator

**Doel**: bewerkingen uitvoeren volgens instructie en afwijkingen direct zichtbaar maken.

**Verantwoordelijkheden**: uitvoering, urenregistratie, materiaalverbruik, kwaliteitscontrole op de werkplek, veiligheid en schoon opleveren.

**Dagelijkse werkzaamheden**: werkorder openen, materiaal en gereedschap controleren, bewerking uitvoeren, meten, registreren en gereedmelden.

**Beslissingen**: of werk kan starten, of een afwijking acceptabel lijkt, wanneer hulp nodig is en wanneer productie moet stoppen.

**Benodigde informatie**: werkinstructie, tekening, materiaalstatus, meetcriteria, planning en vorige bewerkingsstatus.

**Geproduceerde informatie**: voortgang, uren, verbruik, meetwaarden, gereedmelding en afwijkingen.

**Belangrijkste KPI's**: first-time-right, productiviteit, registratietrouw, herwerk en veiligheid.

**Samenwerking**: met Productieleider, Werkvoorbereider, Kwaliteit, Magazijn en collega-operators.

**Ondersteuning door Dimstar**: duidelijke werkopdracht, actuele tekeningen, eenvoudige registratie en laagdrempelige afwijkingsmelding.

## Kwaliteitsmedewerker

**Doel**: aantonen en bewaken dat producten, materialen en processen voldoen aan eisen.

**Verantwoordelijkheden**: keuringen, meetrapporten, blokkades, afwijkingen, leverancierskwaliteit, vrijgave en verbeteracties.

**Dagelijkse werkzaamheden**: inkomende goederen keuren, tussen- en eindcontroles uitvoeren, meetrapporten opstellen en afwijkingen analyseren.

**Beslissingen**: vrijgeven, blokkeren, herstellen, afkeuren, klantafwijking aanvragen of oorzaakonderzoek starten.

**Benodigde informatie**: specificaties, normen, tekeningen, revisies, meetplannen, certificaten en historie.

**Geproduceerde informatie**: keuringsresultaat, vrijgave, afwijkingsrapport, meetrapport en verbeteradvies.

**Belangrijkste KPI's**: afkeurpercentage, herwerk, leveranciersafwijkingen, klantklachten en doorlooptijd keuring.

**Samenwerking**: met Engineer, Werkvoorbereider, Productie, Inkoper, Magazijn en Service.

**Ondersteuning door Dimstar**: traceerbare kwaliteitscriteria, blokkadestatus, afwijkingsworkflow en koppeling met order en product.

## Logistiek

**Doel**: producten compleet, beschermd en volgens afspraak laten vertrekken.

**Verantwoordelijkheden**: verpakking, expeditie, transportplanning, leverdocumenten, verzendstatus en retourstromen.

**Dagelijkse werkzaamheden**: zendingen voorbereiden, transport boeken, documenten controleren, laden coördineren en leverproblemen melden.

**Beslissingen**: welke zending vertrekt wanneer, welke verpakking nodig is, welke transporteur past en wat niet verzendklaar is.

**Benodigde informatie**: vrijgavestatus, afleveradres, orderregels, verpakkingsinstructies, leverdatum en transportvoorwaarden.

**Geproduceerde informatie**: pakbon, verzendmelding, tracking, bewijs van levering en logistieke afwijking.

**Belangrijkste KPI's**: tijdige verzending, levervolledigheid, transportschade, verzendkosten en documentfouten.

**Samenwerking**: met Magazijn, Kwaliteit, Planner, Sales en Finance.

**Ondersteuning door Dimstar**: verzendklare orderlijst, documentgeneratie, statusupdates en koppeling naar facturatie.

## Servicemonteur

**Doel**: geleverde producten operationeel houden en praktijkinformatie terugbrengen naar het bedrijf.

**Verantwoordelijkheden**: installatie, onderhoud, storing, diagnose, reparatie, klantuitleg en serviceverslag.

**Dagelijkse werkzaamheden**: servicebon voorbereiden, onderdelen meenemen, werkzaamheden uitvoeren, klant laten tekenen en vervolgacties melden.

**Beslissingen**: welke oorzaak waarschijnlijk is, welke reparatie nodig is, of garantie van toepassing is en welke onderdelen moeten worden besteld.

**Benodigde informatie**: klantlocatie, serienummer, historie, tekeningen, onderdelenlijst, garantievoorwaarden en eerdere meldingen.

**Geproduceerde informatie**: serviceverslag, uren, onderdelenverbruik, foto's, klantfeedback en verbetervoorstellen.

**Belangrijkste KPI's**: first-time-fix, responstijd, klanttevredenheid, garantieclaims en terugkerende storingen.

**Samenwerking**: met Servicecoördinatie, Engineering, Magazijn, Kwaliteit, Sales en Finance.

**Ondersteuning door Dimstar**: mobiele toegang tot historie, onderdelen, instructies en directe registratie van bevindingen.

## Financiële administratie

**Doel**: financiële werkelijkheid betrouwbaar vastleggen en zorgen dat geleverde waarde wordt gefactureerd en betaald.

**Verantwoordelijkheden**: facturatie, debiteuren, crediteuren, kostentoerekening, margecontrole, btw en periodeafsluiting.

**Dagelijkse werkzaamheden**: facturen maken, betalingen verwerken, inkoopfacturen matchen, open posten bewaken en afwijkingen uitzoeken.

**Beslissingen**: wanneer gefactureerd mag worden, welke afwijking geblokkeerd wordt, welke klant aandacht nodig heeft en welke kosten moeten worden gecorrigeerd.

**Benodigde informatie**: orderafspraken, leveringen, meerwerk, uren, inkoopfacturen, betalingscondities en klantgegevens.

**Geproduceerde informatie**: factuur, betalingsstatus, marge-inzicht, openstaande posten en financiële rapportage.

**Belangrijkste KPI's**: facturatietijd, DSO, margeafwijking, foutieve facturen en openstaande posten.

**Samenwerking**: met Sales, Logistiek, Inkoop, Directeur en Productieleider.

**Ondersteuning door Dimstar**: facturabele gebeurtenissen, order- en leveringscontext, kosteninformatie en uitzonderingen die aandacht vragen.
